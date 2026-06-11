# Research: sources/bpf-next/drivers/ssb/pci.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/pci.c`
- Purpose: PCI-host transport implementation for SSB, including BAR0 core switching, XTAL/PLL power control via PCI config GPIOs, SPROM read/write/parsing, and PCI-backed `ssb_bus_ops`.
- Important symbols: `ssb_pci_switch_coreidx`, `ssb_pci_xtal`, `ssb_pci_get_invariants`, `ssb_pci_ops`, SPROM CRC/parsing helpers, and sysfs attribute `ssb_sprom`.
- Dependencies/integration: used when `bus->bustype == SSB_BUSTYPE_PCI`; supplies invariants to `main.c`, backs MMIO access for all SSB device reads/writes on PCI, and exposes admin SPROM read/write through the parent PCI device.
- ABI/configuration details: supports SPROM revisions 1/2/3, 4/5, and 8 with explicit extraction code into `struct ssb_sprom`; fallback platform SPROM is attempted if on-device CRC checks fail.
- Risks: SPROM extraction is a large hand-decoder of packed fields and revisions; mistakes here corrupt board calibration data. Core access depends on correct BAR0 window switching plus `bus->mapped_device` cache coherence. Power assertions return all-ones reads when the bus is unexpectedly down.
- Study notes: split study into two halves: transport MMIO mechanics and SPROM decoding. The SPROM section is one of the more ABI-sensitive parts of SSB because it translates raw NVRAM layout into runtime calibration structures.
