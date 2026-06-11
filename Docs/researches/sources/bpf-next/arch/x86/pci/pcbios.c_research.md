# Research: sources/bpf-next/arch/x86/pci/pcbios.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/pcbios.c`
- Purpose: BIOS32 and PCI BIOS discovery plus config-space and IRQ-routing access through BIOS far calls.
- Important symbols: BIOS32/PCI signatures, `bios32_service()`, `check_pcibios()`, `pci_bios_read()` / `_write()`, `pci_find_bios()`, `pcibios_get_irq_routing_table()`, `pcibios_set_irq_routing()`, and `pci_pcbios_init()`.
- Dependencies/config: low-level inline assembly `lcall`, executable mapping of BIOS memory via `set_bios_x()`, global `pci_config_lock`, and boot-time `pci_probe` flags.
- Integration role: last-resort PCI access path for legacy systems, also a source of `pcibios_last_bus` and BIOS-provided IRQ routing tables when direct or ECAM access is unavailable or incomplete.
- Risks/study notes: enabling PCI BIOS intentionally makes the BIOS range executable and writable from the kernel’s perspective. Also, BIOS config access is limited to 256-byte config space; extended config needs other backends.
