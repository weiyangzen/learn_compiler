# Research: sources/bpf-next/arch/arm/boot/dts/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/dts/Makefile`
- Purpose: top-level ARM DT subtree dispatcher.
- Important symbols/config: `subdir-y += ...` enumerates vendor/family directories under `arch/arm/boot/dts`.
- Dependencies/integration: Kbuild descends into these subdirectories to collect `dtb-*` targets and overlay flags.
- Risks/study notes: simple index only; coverage and board exposure are defined in child Makefiles.
