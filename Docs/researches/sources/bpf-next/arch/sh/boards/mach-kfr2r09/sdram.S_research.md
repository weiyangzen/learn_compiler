# Research: sources/bpf-next/arch/sh/boards/mach-kfr2r09/sdram.S

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-kfr2r09/sdram.S`
Purpose: board-specific SDRAM self-refresh and resume sequences for KFR2R09. Important symbols: `kfr2r09_sdram_enter_*` and `leave_*`; non-reset-standby resume does a short DBSC re-enable, while reset-standby executes a compact full reinit with hard-coded timing and refresh values. Dependencies/integration: exported to `setup.c` via `sh_mobile_register_self_refresh()`. Risks/study: all controller programming is board/DRAM-specific magic; unlike EcoVec, the reset-standby path is shorter and omits mode-register choreography seen elsewhere.
