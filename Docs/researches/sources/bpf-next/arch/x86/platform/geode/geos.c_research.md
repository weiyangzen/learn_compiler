# Research: sources/bpf-next/arch/x86/platform/geode/geos.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/geode/geos.c`
DMI-based detector for Traverse Technologies GEOS boards, then registers one restart key and three LEDs via `geode-common`. Dependencies are light (`is_geode()`, DMI, shared helper API); risk is limited to exact-string DMI matching and silent no-op on near-miss firmware names.
