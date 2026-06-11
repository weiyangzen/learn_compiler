# Research: sources/bpf-next/arch/sh/boards/mach-se/7724/sdram.S

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7724/sdram.S`
Purpose: SDRAM suspend/resume blob for MS7724SE. Important symbols: `ms7724se_sdram_enter_*` / `leave_*`; reset-standby resume additionally reprograms CPG clocks (`PLLCR`, `FRQCRA`, `LSTATS`) before full DBSC reinitialization. Dependencies/integration: registered from `setup.c` through `sh_mobile_register_self_refresh()`. Risks/study: compared with other SH7724 boards, this path adds clock-controller restoration before DRAM restart, so studying resume issues must include both CPG and DBSC state.
