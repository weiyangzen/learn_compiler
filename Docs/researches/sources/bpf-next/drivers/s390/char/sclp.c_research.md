# Research: sources/bpf-next/drivers/s390/char/sclp.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp.c`
- Purpose: central SCLP request engine: request queueing, interrupt/timer handling, event dispatch, listener registration, mask negotiation, console tuning sysfs, and activation/deactivation state.
- Important symbols: global states (`sclp_running_state`, `sclp_reading_state`, `sclp_activation_state`, `sclp_mask_state`), queue timers, `sclp_add_request()`, `sclp_process_queue()`, `sclp_interrupt_handler()`, `sclp_register()/unregister()`, `sclp_init_mask()`, and `sclp_sync_wait()`.
- Dependencies/integration: everything above SCLP uses this core via `struct sclp_req` and `struct sclp_register`; relies on external IRQ registration, service-call instruction wrapper from `sclp.h`, and platform driver/sysfs scaffolding.
- Risks: many paths depend on subtle state transitions under `sclp_lock`; request timeouts can force queue restart or mark queued requests timed out; callbacks run outside the spinlock, so higher layers must manage their own serialization; trace/debug code is dense but operationally important.
- Study notes: read-event requests are synthesized internally and inserted at queue head when hardware signals pending events; mask negotiation can fall back to 4-byte compatibility mode elsewhere in the stack.
