# Research: sources/binutils-gdb/sim/moxie/moxie-sim.h

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/moxie/moxie-sim.h`
- Purpose: minimal Moxie per-CPU architecture-data definition.
- Important symbols/config: `struct moxie_sim_cpu { unsigned_word registers[19]; }` and `PCIDX 17`; `MOXIE_SIM_CPU(cpu)` casts `CPU_ARCH_DATA`.
- Dependencies: generic `CPU_ARCH_DATA` ownership from simulator core.
- Integration role: provides the storage used by `moxie_pc_get`/`moxie_pc_set`, even though most execution state in `interp.c` lives in the separate global `cpu` union.
- Risks: visible register count (`19`) and `PCIDX` do not match the global interpreter’s `NUM_MOXIE_REGS`/`PC_REGNO` naming, reinforcing the dual-state maintenance hazard.
- Study notes: this header is tiny but important because it reveals the simulator core’s notion of Moxie register storage is not the same object the interpreter mostly mutates.
