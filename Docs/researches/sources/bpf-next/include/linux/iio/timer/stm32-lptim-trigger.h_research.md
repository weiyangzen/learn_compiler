# Research: sources/bpf-next/include/linux/iio/timer/stm32-lptim-trigger.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/timer/stm32-lptim-trigger.h`
Purpose: names and identification hook for STM32 low-power timer based IIO triggers.  
Important symbols: string constants for exported trigger names (`LPTIM*_OUT`, `CH*`) and `is_stm32_lptim_trigger()`.  
Dependencies/integration: used by consumers that need to recognize or request STM32 LPTIM triggers; depends on `iio.h` and `trigger.h`.  
Risks/study notes: when the provider is configured but not linked, the fallback emits a one-time warning and returns false, so callers should not assume link-time availability from Kconfig alone.
