# Research: sources/bpf-next/drivers/pci/pci-bridge-emul.h

Source group: `group-002959-2c8b6a13e351`
Grouped report: `Docs/researches/groups/group-002959-2c8b6a13e351_research.md`

## `sources/bpf-next/drivers/pci/pci-bridge-emul.h`
- Purpose: exported data structures and API for the bridge emulation helper.
- Important symbols: packed config-space mirrors `struct pci_bridge_emul_conf` and `struct pci_bridge_emul_pcie_conf`; callback vtable `struct pci_bridge_emul_ops`; runtime object `struct pci_bridge_emul`; feature flags `PCI_BRIDGE_EMUL_NO_PREFMEM_FORWARD` and `PCI_BRIDGE_EMUL_NO_IO_FORWARD`.
- Dependencies/config: relies on Linux PCI constants and little-endian field types; no internal locking or lifetime management is defined here.
- Integration role: this header is the ABI between PCI host-controller drivers and the generic emulation logic in `pci-bridge-emul.c`.
- Risks/study notes: structure layout must match config-space offsets exactly; callers must initialize identity/config fields, `ops`, `has_pcie`, and optional capability starts carefully; no concurrency guarantees are documented, so serialization is assumed external.
