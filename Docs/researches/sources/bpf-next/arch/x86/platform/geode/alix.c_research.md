# Research: sources/bpf-next/arch/x86/platform/geode/alix.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/geode/alix.c`
Detects PC Engines ALIX boards via BIOS string scans or DMI, then registers a reset key and three GPIO LEDs through `geode-common`. Important symbols are `force`, BIOS signature offsets, `alix_present*()`, and `register_alix()`; dependencies include raw BIOS memory access, DMI, `is_geode()`, and the helper API in `geode-common.h`. Risk is heuristic board detection against fixed firmware layouts, with `force=1` bypassing safeguards.
