<template>
  <article class="data-card" :class="{ clickable: !!route }" @click="handleClick">
    <p>{{ label }}</p>
    <strong><AnimatedNumber :value="value" :suffix="suffix" /></strong>
    <small>{{ hint }}<span v-if="route" class="goto">→ 查看明细</span></small>
  </article>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router';
import AnimatedNumber from './AnimatedNumber.vue';
import { MonitorRoute } from '@/constants/enums';

const props = defineProps<{ label: string; value: number; suffix?: string; hint: string; route?: MonitorRoute }>();
const router = useRouter();

const handleClick = () => {
  if (props.route) {
    router.push(props.route);
  }
};
</script>
