# Research: sources/bpf-next/drivers/net/ethernet/ti/Makefile

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/Makefile`
- Purpose: object composition for TI Ethernet drivers.
- Important symbols: `obj-$(CONFIG_TI_K3_AM65_CPSW_NUSS) += ti-am65-cpsw-nuss.o ...`; `ti-am65-cpsw-nuss-y := am65-cpsw-nuss.o am65-cpsw-ethtool.o`; optional additions `am65-cpsw-qos.o` and `am65-cpsw-switchdev.o`.
- Dependencies/integration: shows `am65-cpsw-ethtool.c` is always part of the AM65 NUSS build, while QoS and switchdev pieces are conditional; also shows shared support libraries (`ti-cpsw-common`, `ti-cpsw-ale`, `ti-cpsw-sl`) reused across TI drivers.
- Risks: build-time composition is nontrivial, so symbol availability in `am65-cpsw-ethtool.c` depends on both unconditional linkage and `IS_ENABLED()` guards.
- Study notes: read this file alongside Kconfig to distinguish compile-time inclusion from runtime feature gating.
