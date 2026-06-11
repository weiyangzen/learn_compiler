# Research: sources/bpf-next/include/sound/sdca_fdl.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/sdca_fdl.h`
- Firmware Download Logic support for SDCA functions, including interrupt-driven transfer state.
- Important symbols: `fdl_state`, `SDCA_CTL_XU_FDL*` handshake masks/states, and helpers `sdca_fdl_alloc_state`, `sdca_fdl_process`, `sdca_fdl_sync`, `sdca_reset_function`.
- Dependencies: completions, delayed work, mutexes, regmap, SDCA interrupt/function types, Kconfig.
- Integration role: orchestrates firmware/chunk transfer cycles and function reset around SDCA interrupts.
- Risks/study notes: state machine is encoded in bitmask macros and async completions; timeout vs IRQ races are explicitly anticipated by `lock` and delayed work, so implementation review should focus there.
