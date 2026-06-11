# Research: sources/bpf-next/arch/arm/boot/dts/xilinx/Makefile

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/boot/dts/xilinx/Makefile`
Purpose: DTB manifest for Xilinx Zynq boards.

Important symbols/configuration: Gated by `CONFIG_ARCH_ZYNQ`; lists various reference and community boards (`zc702`, `zc706`, `zed`, `zybo`, `ebaz4205`, etc.).

Dependencies/integration: Standard DTS build list.

Risks/study notes: No overlay or custom flags; maintenance burden is board inventory only.
