# Research: sources/bpf-next/arch/sh/boards/mach-migor/sdram.S

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-migor/sdram.S`
Purpose: self-refresh enter/leave code for Migo-R using the SBSC, not DBSC. Important symbols: `migor_sdram_enter_*` disables power-down and enables self-refresh by editing `SDCR0`; `leave_*` restores auto-refresh and updates `RTCNT` from `RTCOR`. Dependencies/integration: registered from `setup.c` for suspend modes `SUSP_SH_STANDBY | SUSP_SH_SF`. Risks/study: very small but register-bit manipulations are opaque; this path is simpler than later SH7724 boards.
