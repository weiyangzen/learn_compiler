# Research: sources/bpf-next/drivers/net/ethernet/brocade/Kconfig

Source group: `group-002419-d3065d177e99`
Grouped report: `Docs/researches/groups/group-002419-d3065d177e99_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/Kconfig`
- Purpose: top-level Kconfig entry for Brocade/QLogic BR-series Ethernet drivers.
- Key symbols/config: `config NET_VENDOR_BROCADE` is a menu gate, defaults to `y`, depends on `PCI`, and pulls in `drivers/net/ethernet/brocade/bna/Kconfig`.
- Dependencies/integration: integrates the vendor subtree into the kernel config hierarchy; enabling it alone does not build a driver, it only exposes downstream BR-series options.
- Risks/study notes: no functional logic here, but this gate controls discoverability of the `BNA` driver config; default `y` means vendor submenu appears on PCI-capable builds unless explicitly disabled.
