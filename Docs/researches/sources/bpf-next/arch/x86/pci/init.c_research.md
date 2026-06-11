# Research: sources/bpf-next/arch/x86/pci/init.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/init.c`
- Purpose: ordered arch PCI bootstrap for x86, replacing random `arch_initcall` ordering with an explicit sequence.
- Important symbols: `pci_arch_init()` calls `pci_direct_probe()`, optional `pci_mmcfg_early_init()`, platform hook `x86_init.pci.arch_init()`, MSI domain setup, `pci_pcbios_init()`, `pci_direct_init()`, and DMI probe/alignment checks.
- Dependencies/config: depends on `x86_init` hook tables, direct-config backends, legacy BIOS probing, MMCONFIG, and MSI domain creation.
- Integration role: central dispatcher that chooses/initializes config-space access methods and platform overrides before later subsystem PCI init.
- Risks/study notes: comments explicitly document ordering constraints, especially that BIOS probing may need to run before direct init to seed `pcibios_last_bus`; if PCI discovery differs across platforms, this function is the top-level flow to inspect.
