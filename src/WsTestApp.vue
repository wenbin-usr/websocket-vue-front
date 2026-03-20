<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, ref, watch } from 'vue'
import './WsTestApp.css'

type ConnectionState = 'disconnected' | 'connecting' | 'connected' | 'error'
type LogDirection = 'client->server' | 'server->client' | 'system'

type WsLogItem = {
  id: string
  time: string
  direction: LogDirection
  message: string
}

const wsAddress = ref('ws://localhost:8080/ws')
const connectionState = ref<ConnectionState>('disconnected')
const wsRef = ref<WebSocket | null>(null)
const payload = ref('')
const logs = ref<WsLogItem[]>([])

const logEndRef = ref<HTMLDivElement | null>(null)

const canConnect = computed(
  () => connectionState.value === 'disconnected' || connectionState.value === 'error'
)
const canDisconnect = computed(
  () => connectionState.value === 'connecting' || connectionState.value === 'connected'
)
const canSend = computed(
  () => connectionState.value === 'connected' && payload.value.trim().length > 0
)

function nowTime() {
  return new Date().toLocaleTimeString()
}

function addLog(direction: LogDirection, message: string) {
  logs.value.push({
    id: `${Date.now()}-${Math.random().toString(16).slice(2)}`,
    time: nowTime(),
    direction,
    message,
  })
}

function clearLogs() {
  logs.value = []
  nextTick(() => {
    // 清空后把滚动条移动到底部（让空状态展示更稳定）
    logEndRef.value?.scrollIntoView({ behavior: 'smooth', block: 'end' })
  })
}

function connect() {
  const url = wsAddress.value.trim()
  if (!url) return

  try {
    wsRef.value?.close()
  } catch {
    // ignore
  }

  connectionState.value = 'connecting'

  const socket = new WebSocket(url)
  socket.onopen = () => {
    connectionState.value = 'connected'
    addLog('system', `Connected: ${url}`)
  }

  socket.onmessage = (event) => {
    const data = event.data
    const text = typeof data === 'string' ? data : JSON.stringify(data)
    addLog('server->client', text)
  }

  socket.onerror = () => {
    connectionState.value = 'error'
    addLog('system', 'WebSocket error')
  }

  socket.onclose = (event) => {
    connectionState.value = 'disconnected'
    const reason = event.reason ? `, reason: ${event.reason}` : ''
    addLog('system', `Disconnected (code: ${event.code}${reason})`)
    wsRef.value = null
  }

  wsRef.value = socket
}

function disconnect() {
  try {
    wsRef.value?.close()
  } catch {
    // ignore
  }
}

function send() {
  if (!wsRef.value || wsRef.value.readyState !== WebSocket.OPEN) return
  const text = payload.value
  wsRef.value.send(text)
  addLog('client->server', text)
}

onBeforeUnmount(() => {
  try {
    wsRef.value?.close()
  } catch {
    // ignore
  }
})

watch(
  () => logs.value.length,
  () => {
    logEndRef.value?.scrollIntoView({ behavior: 'smooth', block: 'end' })
  }
)
</script>

<template>
  <div class="wsVueApp">
    <div class="wsGlowBg" aria-hidden="true" />

    <div class="wsLayout">
      <aside class="wsLeft">
        <h2 class="wsTitle">WebSocket 测试</h2>

        <div class="wsGroup">
          <label class="wsLabel" for="wsAddress">WebSocket 服务端地址</label>
          <input
            id="wsAddress"
            class="wsInput"
            v-model="wsAddress"
            placeholder="ws://localhost:8080/ws"
          />
        </div>

        <div class="wsButtons">
          <button class="wsBtn wsBtnPrimary" :disabled="!canConnect" @click="connect">
            连接
          </button>
          <button class="wsBtn" :disabled="!canDisconnect" @click="disconnect">
            断开
          </button>
        </div>

        <div class="wsStatus">
          <span class="wsStatusKey">状态：</span>
          <span
            class="wsStatusValue"
            :class="{
              wsStatusOk: connectionState === 'connected',
              wsStatusErr: connectionState === 'error',
            }"
          >
            {{ connectionState }}
          </span>
        </div>

        <div class="wsGroup">
          <label class="wsLabel" for="wsPayload">要发送的内容</label>
          <textarea
            id="wsPayload"
            class="wsTextarea"
            v-model="payload"
            placeholder="请输入要传输的数据..."
            rows="5"
          />
        </div>

        <div class="wsButtons">
          <button class="wsBtn wsBtnPrimary" :disabled="!canSend" @click="send">
            发送
          </button>
        </div>
      </aside>

      <main class="wsRight">
        <div class="wsRightHeaderRow">
          <div class="wsRightHeader">消息窗口（前端/服务器通信）</div>
          <button
            class="wsClearBtn"
            :disabled="logs.length === 0"
            @click="clearLogs"
            type="button"
            title="清空当前消息列表"
          >
            清空消息
          </button>
        </div>

        <div class="wsLog" role="log" aria-live="polite">
          <div v-if="logs.length === 0" class="wsLogEmpty">暂无消息，请先连接并发送数据。</div>

          <div v-else>
            <div
              v-for="item in logs"
              :key="item.id"
              class="wsLogRow"
              :class="{
                wsLogOut: item.direction === 'client->server',
                wsLogIn: item.direction === 'server->client',
                wsLogSystem: item.direction === 'system',
              }"
            >
              <div class="wsLogTime">{{ item.time }}</div>
              <div class="wsLogDirection">
                {{
                  item.direction === 'client->server'
                    ? '前端 -> 服务器'
                    : item.direction === 'server->client'
                      ? '服务器 -> 前端'
                      : '系统'
                }}
              </div>
              <div class="wsLogMessage">{{ item.message }}</div>
            </div>
          </div>

          <div ref="logEndRef" />
        </div>
      </main>
    </div>
  </div>
</template>

