# Research: sources/bpf-next/drivers/counter/interrupt-cnt.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/interrupt-cnt.c`
Purpose: simple event-driven Counter that increments on an IRQ/GPIO rising edge and can emit Counter change-of-state events. Important symbols are `interrupt_cnt_isr()`, atomic count storage, enable extension callbacks, signal read from optional GPIO, `watch_validate()`, and probe-time construction of one signal/one synapse/one count inside private data. Dependencies include GPIO consumer APIs, generic IRQ APIs, `counter_push_event()`, and cleanup helpers via `guard(mutex)`. Integration role: example/minimal Counter driver and a practical glue driver for interrupt-based pulse counting. Risks/study notes: count width is bounded by `atomic_long_t`, IRQ can come from platform IRQ or GPIO-to-IRQ fallback, and event support is intentionally restricted to channel 0 with `COUNTER_EVENT_CHANGE_OF_STATE`.
