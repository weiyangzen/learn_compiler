# Research: sources/bpf-next/arch/x86/pci/legacy.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/legacy.c`
- Purpose: classic PCI bus discovery path using raw config accesses and BIOS-reported last bus number to find peer host bridges.
- Important symbols: `pci_legacy_init()`, `pcibios_scan_specific_bus()`, `pcibios_fixup_peer_bridges()`, and `pci_subsys_init()` as `subsys_initcall`.
- Dependencies/config: uses `raw_pci_ops`, `pcibios_scan_root()`, `pcibios_last_bus`, `x86_init.pci.init()` / `.init_irq()`, and `jailhouse_paravirt()` to alter probe stride.
- Integration role: fallback enumerator when platform init does not fully own PCI probing; also performs post-scan peer-bus discovery before IRQ init and final `pcibios_init()`.
- Risks/study notes: bus discovery is intentionally conservative and can miss devices if raw config space is unavailable. The Jailhouse stride change is important because it alters function probing density.
