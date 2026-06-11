# Research: sources/bpf-next/arch/x86/include/asm/prom.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/prom.h`
- Small x86 OpenFirmware/device-tree bridge. Declares DT state like `of_ioapic`, `initial_dtb`, `add_dtb()`, `x86_of_pci_init()`, and `x86_flattree_get_config()`, with stubbed no-op fallbacks when `CONFIG_OF` is off.
- Depends on OF, PCI, IRQ, and setup headers; integration role is early boot DT ingestion and PCI/IOAPIC hookup. Main risk is config-dependent behavior: callers must tolerate hard no-ops and `of_ioapic` being a macro constant when OF support is disabled.
