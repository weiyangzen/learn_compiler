# Research: sources/bpf-next/drivers/net/ethernet/adaptec/Kconfig

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/adaptec/Kconfig`
- Purpose: vendor submenu for Adaptec Ethernet drivers.
- Important symbols/config: `NET_VENDOR_ADAPTEC` and `ADAPTEC_STARFIRE`.
- Dependencies: vendor gate depends on `PCI`; `ADAPTEC_STARFIRE` also depends on `PCI` and selects `CRC32` and `MII`.
- Integration role: exposes the `starfire` driver under the Ethernet menu.
- Risks: none in-code; configuration-only.
- Study notes: this file is unrelated to the 8390/Actions runtime code, but it shows the same vendor-menu pattern used throughout the Ethernet subtree.
