# Research: sources/bpf-next/arch/arm/boot/dts/calxeda/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/dts/calxeda/Makefile`
- Purpose: declares Highbank and ECX-2000 DTBs.
- Important symbols/config: `dtb-$(CONFIG_ARCH_HIGHBANK) += highbank.dtb ecx-2000.dtb`.
- Dependencies/integration: both boards are tied to `CONFIG_ARCH_HIGHBANK`.
- Risks/study notes: the pair is duplicated exactly.
