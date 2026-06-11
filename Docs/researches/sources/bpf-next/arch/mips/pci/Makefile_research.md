# Research: sources/bpf-next/arch/mips/pci/Makefile

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/Makefile`
- Purpose: build manifest for MIPS PCI support sources.
- Key symbols/config: core objects are always `pci.o`; platform/bridge support is selected by `CONFIG_*` flags such as `CONFIG_MIPS_BONITO64`, `CONFIG_BCM63XX`, `CONFIG_CAVIUM_OCTEON_SOC`, `CONFIG_PCI_MSI`.
- Dependencies/integration: binds fixup files, host-controller `ops-*` files, and platform drivers into the MIPS PCI subsystem. MSI support for Octeon is gated separately under `CONFIG_PCI_MSI`.
- Risks/study notes: this file is the quickest way to map board/Kconfig names to implementation files; several legacy platforms mix fixups and controller ops in non-obvious pairs.
