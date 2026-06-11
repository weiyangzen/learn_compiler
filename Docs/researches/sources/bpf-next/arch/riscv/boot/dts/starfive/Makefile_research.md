# Research: sources/bpf-next/arch/riscv/boot/dts/starfive/Makefile

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/boot/dts/starfive/Makefile`
Purpose: StarFive DTB list plus DTC overlay metadata.

Important symbols/configuration: `DTC_FLAGS_* := -@` for overlay-capable boards; DTBs for JH7100 and JH7110 boards under `CONFIG_ARCH_STARFIVE`.

Dependencies/integration: overlay flags affect generated DTB symbol sections; board list drives DT build outputs.

Risks: forgetting `-@` would break overlay workflows for marked boards.

Study notes: this is one of the few DTS Makefiles with nontrivial per-target flags.
