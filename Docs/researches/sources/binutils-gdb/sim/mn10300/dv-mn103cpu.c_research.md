# Research: sources/binutils-gdb/sim/mn10300/dv-mn103cpu.c

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mn10300/dv-mn103cpu.c`
MN10300 CPU “device” model that exposes control registers to the simulator bus and delivers reset/NMI/level interrupts into CPU state.

Important symbols/configuration:
- `struct mn103cpu` tracks mapped register block, pending interrupt state, IVRs, and control registers
- `mn103cpu_finish` installs I/O and port callbacks and attaches the register block from the `reg` property
- `deliver_mn103cpu_interrupt` performs stack/PSW/PC updates for NMI and level interrupts and emits `ack`
- `mn103cpu_io_read_buffer` / `mn103cpu_io_write_buffer` implement register accesses

Dependencies/integration:
- Depends on MN10300-specific CPU macros from local `sim-main.h`/`mn10300-sim.h`
- Interacts with the generic hardware framework (`hw_*`) and event queue
- Consumes interrupt levels from `mn103int` and acknowledges accepted ones back out

Risks:
- Assumes only processor 0 exists
- Reset path aborts rather than modeling full hardware reset
- Pending interrupt scheduling is intentionally simple and potentially inefficient
- Register map is only partially modeled; many writes are ignored

Study notes:
- Read together with `dv-mn103int.c`; this file is the CPU-side half of interrupt delivery
- The `reg` property determines where the CPU control block becomes memory-mapped
