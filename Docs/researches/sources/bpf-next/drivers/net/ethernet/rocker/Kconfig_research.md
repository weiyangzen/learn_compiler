# Research: sources/bpf-next/drivers/net/ethernet/rocker/Kconfig

Source group: `group-002633-ae21202c2363`
Grouped report: `Docs/researches/groups/group-002633-ae21202c2363_research.md`

## `sources/bpf-next/drivers/net/ethernet/rocker/Kconfig`
- Purpose: Kconfig entry for the Rocker switch driver family.
- Important symbols/configuration: `NET_VENDOR_ROCKER` is the vendor menu gate; `ROCKER` is the actual tristate driver option, depending on `PCI && NET_SWITCHDEV && BRIDGE` and selecting `CRC32`.
- Dependencies: build-time integration with PCI, switchdev, and bridge subsystems.
- Integration role: exposes the driver as module `rocker` and ensures it is only offered when switchdev-style bridge offload infrastructure is available.
- Risks: marked `EXPERIMENTAL`; no runtime details here, but the dependency set shows it is tightly coupled to Linux bridge/switchdev infrastructure.
- Study notes: this file is small but tells you the driver is PCI-based, switch-oriented, and not a plain Ethernet NIC.
