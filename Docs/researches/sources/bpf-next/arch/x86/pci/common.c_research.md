# Research: sources/bpf-next/arch/x86/pci/common.c

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/pci/common.c`
- Purpose: core x86 PCI glue: raw config dispatch, root-bus scanning, DMI-based policy quirks, boot-parameter parsing, device enable/disable hooks, and MSI-domain setup.
- Important symbols/configuration: global `pci_probe` bitmask drives most policy; `raw_pci_ops`/`raw_pci_ext_ops` select config backends; `pci_root_ops` is the bus `pci_ops`; `pcibios_setup()` parses `pci=` options such as `conf1`, `nommconf`, `use_crs`, `no_e820`, `assign-busses`, and more.
- Dependencies: ACPI integration, DMI, resource survey/sorting, VMD/MSI support, boot setup-data parsing, irqdomain support, `bus_numa` helpers, and whatever backend filled `raw_pci_ops`.
- Integration role: this is the x86 arch PCI hub joining platform discovery, root-bus probing, kernel command-line policy, and per-device setup.
- Risks: many global flags interact, and precedence is split across DMI defaults, ACPI, and explicit cmdline parsing. Root-bus scanning falls back to broad default resources when native/ACPI data is absent.
- Study notes: read in layers: raw access wrappers, DMI quirk tables, root scanning (`pcibios_scan_root()`), then `pcibios_setup()` for policy surface area.
