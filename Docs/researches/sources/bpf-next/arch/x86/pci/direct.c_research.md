# Research: sources/bpf-next/arch/x86/pci/direct.c

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/pci/direct.c`
- Purpose: low-level direct PCI configuration-space access via type 1 and type 2 legacy mechanisms, including probe/sanity logic and optional type-1 extended config access.
- Important symbols/configuration: `pci_direct_conf1` and `pci_direct_conf2` implement `struct pci_raw_ops`; `pci_direct_probe()` selects the working type; `pci_direct_init()` publishes the chosen backend and enables type-1 extended access when `PCI_HAS_IO_ECS` is set.
- Dependencies: raw port I/O (`0xCF8`/`0xCFC`), `pci_config_lock`, DMI BIOS year heuristic, resource reservation for config ports, and the global `pci_probe` flags.
- Integration role: foundational backend for both normal config-space access and early/platform code that depends on direct type-1/type-2 probing decisions.
- Risks: type 2 is tightly constrained (`dev & 0x10` invalid, only 256-byte config space). Sanity checks are heuristic and intentionally permissive for newer systems. Extended config support over type 1 depends on the separate AMD IO ECS path.
- Study notes: this file explains where `raw_pci_ops` comes from and why some later code checks `PCI_HAS_IO_ECS`.
