# Research: sources/bpf-next/drivers/ipack/carriers/Kconfig

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/ipack/carriers/Kconfig`
- Purpose: Kconfig entry for the TEWS TPCI-200 carrier driver.
- Important symbols/config: `config BOARD_TPCI200`, `depends on IPACK_BUS` and `PCI`.
- Dependencies/integration: enables `tpci200.o` carrier support underneath the IPACK framework.
- Study notes: no hidden selects; carrier support is opt-in.
