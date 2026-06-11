# Research: sources/bpf-next/arch/arm64/boot/dts/Makefile

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/Makefile`
Purpose: top-level DTS vendor directory manifest for arm64. It contributes only `subdir-y` entries, so integration is through Kbuild recursion into vendor trees; the main study point is that board coverage is partitioned by vendor here, and missing/renamed subdirs would break DT discovery.
