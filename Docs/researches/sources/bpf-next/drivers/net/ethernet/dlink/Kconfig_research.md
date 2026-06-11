# Research: sources/bpf-next/drivers/net/ethernet/dlink/Kconfig

Source group: `group-002444-23d960311936`
Grouped report: `Docs/researches/groups/group-002444-23d960311936_research.md`

## `sources/bpf-next/drivers/net/ethernet/dlink/Kconfig`
- Purpose: Kconfig menu for D-Link Ethernet drivers under `drivers/net/ethernet/dlink`.
- Important symbols/configuration: `NET_VENDOR_DLINK` vendor menu, `DL2K`, `SUNDANCE`, and `SUNDANCE_MMIO`. `DL2K` selects `CRC32`; `SUNDANCE` selects `CRC32` and `MII`; `SUNDANCE_MMIO` is an explicit transport-mode toggle.
- Dependencies/integration: gated by `PCI`; this file controls whether the D-Link drivers are built and which low-level I/O mode Sundance uses.
- Risks: `SUNDANCE_MMIO` help explicitly warns MMIO is not the safe default because PIO avoids bugs on some chips. That config choice is operationally important.
- Study notes: this file is pure build-time policy; no runtime logic is visible here.
