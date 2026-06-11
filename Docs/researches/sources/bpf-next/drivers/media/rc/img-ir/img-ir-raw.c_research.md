# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-raw.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-raw.c`
- Raw-mode companion for the ImgTec block: forwards edge interrupts to rc-core software decoders instead of using the hardware protocol engine.
- `img_ir_refresh_raw()` de-duplicates back-to-back rise/fall IRQ noise using `last_status`, reports edges with `ir_raw_event_store_edge()`, and `img_ir_echo_timer()` emits a final sample after `ECHO_TIMEOUT_MS`.
- Depends on `img-ir.h` register access, rc-core raw APIs, timers, and the shared driver spinlock.
- Study note: the echo timer is essential because software decoders expect a terminating sample even when the hardware stops producing edges.
