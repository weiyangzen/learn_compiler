# Research: sources/bpf-next/arch/arm/common/Kconfig

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/Kconfig`
Purpose: Defines small ARM-common internal config symbols.

Important symbols/configuration: `SA1111`, `KRAIT_L2_ACCESSORS`, `SHARP_LOCOMO`, `SHARP_PARAM`, `SHARP_SCOOP`; `SA1111` selects `ZONE_DMA` on `ARCH_SA1100`.

Dependencies/integration: Drives object inclusion in `arch/arm/common/Makefile` and availability of legacy platform support code.

Risks/study notes: Mostly hidden bools without prompts; enablement likely comes from machine/platform Kconfig selects.
