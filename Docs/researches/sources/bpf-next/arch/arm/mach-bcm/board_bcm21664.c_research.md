# Research: sources/bpf-next/arch/arm/mach-bcm/board_bcm21664.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/board_bcm21664.c`
- Purpose and role: BCM21664 machine descriptor with Kona L2-cache bringup.
- Key symbols/config: `bcm21664_init()` calls `kona_l2_cache_init()`, DT compat `"brcm,bcm21664"`.
- Dependencies, risks, study notes: assumes secure monitor-backed L2 enabling path is available or harmlessly skipped.
