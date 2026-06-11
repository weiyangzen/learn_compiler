# Research: sources/bpf-next/arch/alpha/kernel/pci.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/pci.c`
Purpose: Alpha PCI core setup, hose enumeration, resource alignment, quirks, SRM-state save/restore, and `pciconfig_iobase`.
Important symbols: global hose list (`hose_head`, `pci_isa_hose`), `pcibios_align_resource`, `common_init_pci`, `alloc_pci_controller`, `pcibios_fixup_bus`, `pcibios_set_master`, `pci_restore_srm_config`.
Dependencies/integration: works through machine-vector PCI ops/IRQ mapping, Linux PCI host-bridge APIs, and Alpha DMA window globals such as `__direct_map_base`.
Risks/study notes: resource alignment contains Alpha sparse-space alias avoidance rules; Cypress quirk can shrink direct-map or SG DMA windows to avoid BIOS ROM overlap; SRM config preservation is compile-time/firmware dependent.
