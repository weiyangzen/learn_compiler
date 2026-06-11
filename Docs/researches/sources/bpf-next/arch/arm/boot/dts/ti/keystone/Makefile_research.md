# Research: sources/bpf-next/arch/arm/boot/dts/ti/keystone/Makefile

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/boot/dts/ti/keystone/Makefile`
Purpose: DTB list for TI Keystone SoCs.

Important symbols/configuration: Gated by `CONFIG_ARCH_KEYSTONE`; includes K2HK/K2L/K2E/K2G EVMs and K2G ICE.

Dependencies/integration: Standard TI subdirectory Kbuild fragment.

Risks/study notes: No overlay logic here; simple mapping from platform config to DTBs.
