<script lang="ts" setup>
import type { ResourceView } from '../view'
import { useTheme } from '../composables/theme'
import { useView } from '../composables/view'
import { isDisabled } from '../view'

const view = useView<ResourceView>()
const theme = useTheme()
</script>

<template>
  <div v-if="isDisabled(view) && view.disabled !== true" class="RDisabled vp-doc">
    <div class="danger custom-block github-alert">
      <p class="custom-block-title">
        {{ theme.view.disabled.title }}
      </p>
      <p>{{ view.disabled.message }}</p>
    </div>
  </div>
</template>

<style scoped></style>
