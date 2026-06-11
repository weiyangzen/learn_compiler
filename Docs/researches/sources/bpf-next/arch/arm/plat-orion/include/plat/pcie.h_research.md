# Research: sources/bpf-next/arch/arm/plat-orion/include/plat/pcie.h

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/include/plat/pcie.h`
Purpose: public interface for Orion PCIe controller register access and config-space transactions.

Important symbols/configuration: helpers for device ID/revision/link state, bus-number get/set, reset/setup, and multiple config-read variants (`rd_conf`, `rd_conf_tlp`, `rd_conf_wa`) plus `wr_conf`.

Dependencies: `struct pci_bus`, MMIO base pointers, and PCI core code.

Integration role: machine-specific PCIe host code can use these low-level routines to manage the Orion PCIe block without duplicating register encodings.

Risks: low-level API directly exposes controller quirks (`_tlp`, `_wa` variants), so callers must pick the correct access method for their hardware errata path.

Study notes: the header suggests three read paths exist for normal operation, TLP/header-log fallback, and workaround memory windows; `pcie.c` shows the exact differences.
