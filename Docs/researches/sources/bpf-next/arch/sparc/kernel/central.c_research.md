# Research: sources/bpf-next/arch/sparc/kernel/central.c

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/central.c`
Purpose: Sunfire/Starfire central FHC and clock-board platform drivers, mainly to map control regs and spawn LED child devices. Important symbols: `clock_board`/`fhc` structs, slot-count logic, `clock_board_probe()`, `fhc_probe()`, and `sunfire_init()`. Integration/risk/study: these drivers consume OF resources and expose LED resources as synthetic platform devices; cleanup/remove paths are absent here, so lifetime is effectively boot-long.
