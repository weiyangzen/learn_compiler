# Research: sources/bpf-next/drivers/infiniband/hw/mana/Kconfig

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/Kconfig`
- Purpose: adds the MANA RDMA driver build option.
- Key symbols/deps: `CONFIG_MANA_INFINIBAND` is `tristate`; depends on `NETDEVICES`, `ETHERNET`, `PCI`, and `MICROSOFT_MANA`.
- Risks/study notes: this driver is explicitly coupled to the Ethernet/MANA stack rather than being standalone RDMA-only hardware support.
