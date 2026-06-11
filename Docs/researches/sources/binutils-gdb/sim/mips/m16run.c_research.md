# Research: sources/binutils-gdb/sim/mips/m16run.c

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mips/m16run.c`
Execution loop for the mixed MIPS16/MIPS32 simulator mode.

Important symbols/configuration:
- `sim_engine_run` is the only entry point here
- Uses `cia & 1` to distinguish MIPS16 vs normal 32-bit instruction stream
- Dispatches through generated decoders: `m16_idecode_issue` or `m32_idecode_issue`
- Executes `ENGINE_ISSUE_PREFIX_HOOK()` each cycle, then processes simulator events

Dependencies/integration:
- Depends on generated headers `m16_idecode.h` and `m32_idecode.h`
- Uses `IMEM16` / `IMEM32` macros and event queue support from `sim-main.h` / `sim-engine.h`

Risks:
- ISA mode detection is purely PC-bit based in this loop
- Event processing mutates PC after each tick, so control flow depends on external event handlers and exceptions

Study notes:
- Minimal wrapper: most behavior lives in generated decode/semantics and `ENGINE_ISSUE_PREFIX_HOOK`
- Compare with `micromipsrun.c` to see the more explicit ISA-mode state machine
