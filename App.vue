<template>
  <view class="app-container">
    <!-- Navigation Bar -->
    <view class="status-bar"></view>
    
    <!-- Main Content -->
    <view class="main-content">
      <router-view></router-view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'

onMounted(() => {
  console.log('LEGO Member Center Mini Program Loaded')
})
</script>

<style scoped>
.app-container {
  width: 100%;
  height: 100vh;
  background-color: #f5f5f5;
}

.status-bar {
  height: var(--status-bar-height);
}

.main-content {
  flex: 1;
  overflow-y: auto;
}
</style>