# Research: sources/bpf-next/drivers/w1/w1_io.c

Source group: `group-003511-821960f945a0`
Grouped report: `Docs/researches/groups/group-003511-821960f945a0_research.md`

## `sources/bpf-next/drivers/w1/w1_io.c`
Purpose: low-level bit/byte/block/reset I/O primitives, CRC8, ROM match/resume helpers, and strong-pullup orchestration used by the whole subsystem. Important symbols are timing knobs `delay_coef` and `disable_irqs`, `w1_touch_bit()`, `w1_triplet()`, `w1_reset_bus()`, `w1_reset_select_slave()`, `w1_reset_resume_command()`, and `w1_next_pullup()` with pre/post-write hooks. Dependencies are the `w1_bus_master` callback set supplied by physical master drivers and the private core header. Integration role: shared hardware-abstraction layer between high-level family logic and board-specific master implementations. Risk/study note: timing is partly busy-wait/IRQ-sensitive and partly sleep-based; correctness depends on master callbacks matching W1 electrical semantics, especially around pullup timing and read-slot sampling.
