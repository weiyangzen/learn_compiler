# Research: sources/bpf-next/drivers/net/ethernet/qlogic/Makefile

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/Makefile`
- Purpose: maps QLogic Kconfig symbols to the concrete driver objects/subdirectories that should be built.
- Important symbols: `obj-$(CONFIG_QLA3XXX)`, `obj-$(CONFIG_QLCNIC)`, `obj-$(CONFIG_NETXEN_NIC)`, `obj-$(CONFIG_QED)`, `obj-$(CONFIG_QEDE)`.
- Dependencies: the Kconfig symbols defined in the adjacent `Kconfig`.
- Integration role: top-level build router for the QLogic Ethernet vendor subtree.
- Risks: minimal; this file is simple dispatch logic only.
- Study notes: `QED` and `QEDE` are split, so the Ethernet driver depends on a separately built core directory.
