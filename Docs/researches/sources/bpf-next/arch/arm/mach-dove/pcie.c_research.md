# Research: sources/bpf-next/arch/arm/mach-dove/pcie.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/pcie.c`
- Purpose and role: legacy PCIe host controller support for Dove, including resource setup, config-space access, IRQ mapping, and port discovery.
- Key symbols/config: `struct pcie_port`, `dove_pcie_setup()`, `pcie_rd_conf()/wr_conf()`, `rc_pci_fixup()`, `dove_pcie_init()`.
- Dependencies, risks, study notes: depends on shared Orion PCIe helpers and hardcoded MBUS windows from `common.c`. Root complex fixup clears BARs/class to stop Linux from misinterpreting the RC as a device.
