# Research: sources/bpf-next/arch/m68k/coldfire/pci.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/coldfire/pci.c`
ColdFire host-PCI bridge implementation. Important symbols are config-space accessors `mcf_pci_readconfig()`/`writeconfig()`, slot-to-device/IRQ translation tables, resource windows for PCI MEM/IO/bus numbers, and `mcf_pci_init()` which resets the bus, programs bridge windows, maps IO/config space with `ioremap`, and scans the root bus. Integration is subsystem-level host bridge support; risks are fixed host slot whitelist logic, MMIO-heavy sequencing, and dependence on platform address constants from `m54xxpci.h`.
