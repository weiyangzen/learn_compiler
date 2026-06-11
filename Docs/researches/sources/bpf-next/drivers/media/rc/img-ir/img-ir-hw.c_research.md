# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-hw.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-hw.c`
- Core hardware-decoder implementation for the ImgTec IR block: preprocesses per-protocol decoder tables, converts abstract timings into register values, manages rc-core protocol/filter changes, and drives suspend/repeat/wakeup behavior.
- Key symbols are the global `img_ir_decoders[]` registry, timing conversion helpers (`img_ir_timing_range_convert()`, `img_ir_timings_convert()`), decoder lifecycle (`img_ir_set_decoder()`, `img_ir_change_protocol()`), ISR path (`img_ir_isr_hw()`), and PM/clock hooks (`img_ir_enable_wake()`, `img_ir_change_frequency()`).
- Depends on `img-ir.h` register accessors/macros, `img-ir-hw.h` decoder structs, rc-core (`rc_keydown()`, `rc_repeat()`, filters/protocol callbacks), timers, spinlocks, and optional common clock + PM support.
- Main risks/study points are concurrency and mode transitions: timers are explicitly torn down around decoder switches, filter state changes also rewrite IRQ enables, and hardware quirks can temporarily disable the decoder and restore it via `suspend_timer`.
