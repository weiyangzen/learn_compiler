# Research: sources/binutils-gdb/sim/mn10300/interp.c

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/mn10300/interp.c`
- Purpose: main MN10300 simulator front-end. It opens/configures `SIM_DESC`, installs register/PC accessors, builds optional board-level memory/hardware topology, handles inferior creation, core fault signaling, software exceptions, and most FPU helper operations.
- Important symbols/config: global `struct _state State` is the architectural state store; `board` selects a board profile via `--board`; `sim_open` hardcodes little-endian defaults and base memory regions, and the `stdeval1` profile adds many `sim_hw_parse` devices plus MMIO regions. `sim_create_inferior` zeroes `State`, initializes `PC`, and sets `PSW_FE` for `bfd_mach_am33_2`.
- Dependencies: simulator framework (`sim_state_alloc`, `sim_cpu_alloc_all`, `sim_parse_args`, `sim_config`, `sim_engine_halt`), BFD entrypoint lookup, hardware parser/command layer, and `sim-fpu` helpers/macros from `mn10300-sim.h`.
- Integration role: this is the glue between generic sim infrastructure and MN10300-specific execution code generated elsewhere; it exposes core signal hooks and exception callbacks that generated engine/semantics code can rely on.
- Risks: `board` is global process state, not per-`SIM_DESC`; manual `zalloc`/`strcpy` handling never frees prior board strings; register fetch/store assumes 32-bit little-endian layout; `program_interrupt` mutates stack and PC through backdoor memory/register macros and uses a static recursion guard, so multi-CPU or reentrant behavior would be fragile.
- Study notes: the `stdeval1` block documents the simulated SoC wiring; the FPU helpers encode target-specific exception semantics around generic `sim_fpu` arithmetic and are central to FP behavior.
