# Research: sources/binutils-gdb/sim/mips/dv-tx3904cpu.c

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mips/dv-tx3904cpu.c`
- Purpose: virtual hardware device modeling TX3904 CPU-side external interrupt delivery.
- Important symbols/configuration: `struct tx3904cpu` tracks pending reset/NMI/level and a scheduled event; ports are `reset`, `nmi`, `level`; `deliver_tx3904cpu_interrupt` translates pending inputs into MIPS exception signals or deferred retry.
- Dependencies/integration: plugs into the simulator hardware framework (`hw-main.h`), uses `STATE_CPU(sd, 0)` and MIPS exception macros like `SignalExceptionInterrupt`.
- Risks/study notes: explicitly assumes a single processor (`CPU 0`); interrupt delivery is event-polled every cycle until mask conditions allow it, which is correct enough but inefficient; `level==0` is represented as `pending_level=-1` to clear CAUSE bits.
