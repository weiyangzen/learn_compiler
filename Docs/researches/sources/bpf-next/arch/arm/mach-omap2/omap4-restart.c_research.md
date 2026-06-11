# Research: sources/bpf-next/arch/arm/mach-omap2/omap4-restart.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap4-restart.c`
- Purpose: restart hook for OMAP4/5-class systems.
- Important symbols: `omap44xx_restart()`.
- Dependencies: `omap_prm_reset_system()`.
- Integration role: minimal reset entry point without scratchpad boot-mode handling.
- Study notes: comment notes possible future preservation of reboot command but currently ignores it.
