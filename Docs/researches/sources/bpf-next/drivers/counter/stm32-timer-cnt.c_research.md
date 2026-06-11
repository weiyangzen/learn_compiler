# Research: sources/bpf-next/drivers/counter/stm32-timer-cnt.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/stm32-timer-cnt.c`
Purpose: richer STM32 timer Counter driver supporting plain count, encoder modes, capture channels, overflow tracking, and event watches. Important symbols are count/function/direction/ceiling/enable/prescaler/capture callbacks, `stm32_count_events_configure()`, `stm32_count_watch_validate()`, ISR `stm32_timer_cnt_isr()`, and helpers for capture-channel configuration and encoder capability detection from DT. Dependencies include STM32 timer MFD registers, optional IRQ topology, regmap, clk, pinctrl PM, and the generic Counter chrdev events path. Integration role: exposes one logical count with up to five abstract signals and uses Counter events for capture/overflow. Risks/study notes: signal array is intentionally stable even when some channels do not exist, so userspace must inspect actions rather than assume availability; capture enable/disable is driven indirectly by active watch lists and DIER bits.
