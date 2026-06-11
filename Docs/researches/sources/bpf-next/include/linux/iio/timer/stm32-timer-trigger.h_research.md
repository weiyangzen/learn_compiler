# Research: sources/bpf-next/include/linux/iio/timer/stm32-timer-trigger.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/timer/stm32-timer-trigger.h`
Purpose: names and identification hook for STM32 general timer based IIO triggers.  
Important symbols: many `TIM*_TRGO/TRGO2/CH*` name constants and `is_stm32_timer_trigger()`.  
Dependencies/integration: lets STM32 consumers refer to trigger names without duplicating strings; trigger detection is conditional on `CONFIG_IIO_STM32_TIMER_TRIGGER`.  
Risks/study notes: mostly string ABI; any naming mismatch with provider registration breaks DT/userspace references.
