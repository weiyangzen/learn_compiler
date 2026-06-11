# Research: sources/binutils-gdb/sim/microblaze/interp.c

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/microblaze/interp.c`
- Purpose: main execution loop, decode/dispatch glue, register access shims, simulator startup, and inferior creation for the MicroBlaze simulator.
- Important symbols/configuration: `sim_engine_run` fetches 32-bit instructions, uses `get_insn_microblaze` plus `microblaze.isa` action expansion, handles delay slots and special `HALT`/`brk`/syscall cases; `set_initial_gprs` resets architectural state and immediate-extension tracking.
- Dependencies/integration: depends on `microblaze-sim.h`, `microblaze.h`, `microblaze-dis.h`, simulator memory/syscall/event APIs, and BFD entrypoint handling; register/PC fetch-store hooks are installed in `sim_open`.
- Risks/study notes: cycle counters are accumulated after an infinite loop, so the bottom accounting block is unreachable as written; delay-slot execution is manually re-decoded and rejects branch/return-in-delay-slot at runtime; syscall handling is encoded through `brki` with `IMM == 8`.
