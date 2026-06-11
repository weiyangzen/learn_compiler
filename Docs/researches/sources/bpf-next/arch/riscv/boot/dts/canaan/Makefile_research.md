# Research: sources/bpf-next/arch/riscv/boot/dts/canaan/Makefile

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/boot/dts/canaan/Makefile`
Purpose: Canaan/K210 DTB list.

Important symbols/configuration: `canaan_kd233`, `k210_generic`, several Sipeed boards under `CONFIG_ARCH_CANAAN`.

Dependencies/integration: selects generated DTBs for Canaan-based builds.

Risks: none in-file.

Study notes: includes both generic SoC and concrete board variants.
