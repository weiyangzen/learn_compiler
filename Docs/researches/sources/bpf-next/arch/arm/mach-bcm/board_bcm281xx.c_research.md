# Research: sources/bpf-next/arch/arm/mach-bcm/board_bcm281xx.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/board_bcm281xx.c`
- Purpose and role: BCM281xx board file with watchdog-based restart and Kona L2 init.
- Key symbols/config: `bcm281xx_restart()` maps `"brcm,kona-wdt"` and writes a short watchdog timeout, `bcm281xx_init()` calls `kona_l2_cache_init()`.
- Dependencies, risks, study notes: restart implementation spins forever after arming reset. It depends on DT mapping of the watchdog block and assumes the watchdog reset path is functional.
