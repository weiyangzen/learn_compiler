# Research: sources/bpf-next/arch/x86/pci/early.c

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/pci/early.c`
- Purpose: very early direct PCI config access helpers used before the main PCI subsystem is initialized.
- Important symbols/configuration: `read_pci_config*()` and `write_pci_config*()` perform raw type-1 cycles directly; `early_pci_allowed()` gates use based on `pci_probe`.
- Dependencies: only port I/O and the `pci_probe` policy bits from the wider x86 PCI subsystem.
- Integration role: bootstrap utility used by early host-bridge probing paths such as `amd_bus.c` and `broadcom_bus.c`.
- Risks: assumes type-1 config access and does no locking or richer validation, which is fine only in early boot.
- Study notes: this is intentionally minimal; it exists so early platform code does not depend on full `raw_pci_ops` setup.
