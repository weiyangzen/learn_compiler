# Research: sources/binutils-gdb/sim/m68hc11/interrupts.c

Source group: `group-000627-2b83c34b00da`
Grouped report: `Docs/researches/groups/group-000627-2b83c34b00da_research.md`

## `sources/binutils-gdb/sim/m68hc11/interrupts.c`
- Purpose: models the interrupt controller/state machine, including pending-mask maintenance, vector dispatch, latency/history tracking, and simulator CLI commands for interrupt breakpoints.
- Important symbols/config: `interrupt_names`, `idefs`, `interrupts_initialize`, `interrupts_reset`, `interrupts_update_pending`, `interrupts_get_current`, `interrupts_process`, `interrupts_raise`, `interrupts_info`, plus CLI options `interrupt-info`, `interrupt-catch`, `interrupt-clear`.
- Dependencies: shared IO-register images in `m68hc11_sim_cpu`, simulator stop/halt APIs, memory/vector reads, and CPU CCR helpers.
- Integration role: device models call `interrupts_update_pending` after mutating status/enable bits; the CPU execution path calls `interrupts_process` after instructions to actually service pending interrupts.
- Risks: the “interrupts raised” accounting is not purely “raised by hardware” because `interrupts_process` increments it on taken interrupts and `interrupts_raise` increments it manually; priority is driven by `interrupt_order`, but only identity ordering is visible here; pending-mask logic assumes interrupt count fits the underlying bitmask width.
- Study notes: SWI and illegal-instruction interrupts are treated specially and bypass normal masking; bootstrap reset rewrites vectors into RAM when `cpu_mode == M6811_SMOD`, which materially changes startup behavior.
