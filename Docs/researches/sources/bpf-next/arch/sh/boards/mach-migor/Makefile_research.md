# Research: sources/bpf-next/arch/sh/boards/mach-migor/Makefile

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-migor/Makefile`
Purpose: build rules for Migo-R. Important configuration: always links `setup.o` and `sdram.o`, and conditionally links `lcd_qvga.o` only for `CONFIG_SH_MIGOR_QVGA`. Integration role: keeps QVGA panel code out of WVGA builds. Risks/study: the LCD helper object is configuration-coupled to panel type, not just to LCDC presence.
