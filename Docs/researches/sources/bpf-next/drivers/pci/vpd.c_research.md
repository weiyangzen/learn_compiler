# Research: sources/bpf-next/drivers/pci/vpd.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pci/vpd.c`
Purpose: PCI core support for Vital Product Data access, sizing, sysfs exposure, and helper parsers/checksums. Important symbols: `pci_vpd_size()` parses LRDT/SRDT tags to discover usable VPD length; `pci_vpd_read()`/`pci_vpd_write()` perform serialized config-space transfers through `PCI_VPD_ADDR`/`PCI_VPD_DATA`; exported helpers include `pci_vpd_alloc()`, `pci_read_vpd[_any]()`, `pci_write_vpd[_any]()`, `pci_vpd_find_*()`, and `pci_vpd_check_csum()`. Dependencies: PCI config accessors, runtime PM wrappers, `struct pci_dev::vpd`, sysfs `BIN_ATTR(vpd)`, and quirk/fixup registration macros. Integration role: this is the generic PCI VPD implementation used both by kernel consumers and by the device `vpd` binary sysfs file, with optional function-0 indirection for multi-function devices. Risks/study notes: VPD length discovery is defensive because malformed EEPROM layouts are common; accesses can time out on firmware bugs; writes require 4-byte alignment; several vendor quirks either disable VPD entirely or extend assumed size beyond parsed end tags.
