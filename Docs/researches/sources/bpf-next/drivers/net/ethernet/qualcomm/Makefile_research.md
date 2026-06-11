# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/Makefile

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/Makefile`
- Purpose: Kbuild wiring for Qualcomm Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_QCA7000)` for shared common object, composed modules `qcaspi-objs` and `qcauart-objs`, always-entered `emac/` subdir via `obj-y += emac/`, optional `ppe/` and `rmnet/` subdirs.
- Dependencies: directly mirrors the Kconfig options in the same directory; object composition shows how protocol-specific frontends reuse `qca_7k_common.o`.
- Integration role: determines which Qualcomm driver objects are compiled and how multi-object modules are linked.
- Risks: none visible beyond standard Kbuild coupling to Kconfig.
- Study notes: `emac/` is unconditional at the directory level because the subdir Makefile does its own `CONFIG_QCOM_EMAC` gating.
