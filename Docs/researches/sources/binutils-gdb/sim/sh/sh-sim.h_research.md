# Research: sources/binutils-gdb/sim/sh/sh-sim.h

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/sh/sh-sim.h`
Purpose: SH simulator state layout definition, centered on `saved_state_type`.

Important symbols/configuration:
- `regstacktype` for SH2A register-bank snapshots.
- `saved_state_type` union:
  - `asregs` structured architectural/runtime state.
  - `asints[40]` alternate flat integer view.
- `asregs` includes:
  - GPRs + `pc`
  - FP/system-register unions
  - control-register union
  - execution bookkeeping (`ticks`, `stalls`, `cycles`, `exception`, etc.)
  - memory/profiling/DSP memory pointers
  - machine type and register-bank storage
- Profiling constants: `PROFILE_FREQ`, `PROFILE_SHIFT`.

Dependencies:
- Used heavily by `interp.c`.

Integration role:
- Defines the ABI of simulator runtime state shared across execution, debugger access, profiling, and DSP support.

Risks:
- Dense unions/overlays make layout-sensitive assumptions easy to break.
- Header comment says “Moxie Simulator definition”, clearly stale and misleading.
- State packs both architectural and host runtime fields, so accidental zeroing/copying has broad effects.

Study notes:
- Understanding `saved_state_type` is prerequisite for reading `interp.c`.
- The unioned FP/system/control register layout is intentionally alias-heavy.
