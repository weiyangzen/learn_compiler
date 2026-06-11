# Research: sources/binutils-gdb/sim/ft32/ft32-sim.h

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/ft32/ft32-sim.h`
- Purpose: defines the FT32 per-CPU architectural state stored in `CPU_ARCH_DATA`.
- Important symbols/config: hard register numbers are fixed as `FP=29`, `CC=30`, `SP=31`. `struct ft32_cpu_state` carries `regs[32]`, `pc`, instruction/cycle counters, a timer threshold, PM write-port state (`pm_unlock`, `pm_addr`), and an `exception` slot.
- Dependencies: includes `sim/sim-ft32.h` for register numbering visible to other tools and uses `CPU_ARCH_DATA` through `FT32_SIM_CPU(cpu)`.
- Integration role: shared state object for the FT32 interpreter, register accessors, inferior creation, and simulated I/O/program-memory write behavior.
- Risks: state is minimal and interpreter-owned; any new architectural feature likely requires extending this struct and coordinating register ABI expectations with GDB.
- Study notes: `next_tick_cycle` and `exception` are present but barely used in the visible code, suggesting unfinished or externally-consumed behavior worth tracing.
