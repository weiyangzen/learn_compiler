# Research: sources/bpf-next/drivers/pci/controller/pci-loongson.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-loongson.c`
- Purpose: Loongson host-controller support covering DT-probed config-window hosts and ACPI ECAM initialization, plus multiple PCI fixups/quirks for Loongson bridges/devices.
- Important symbols: 
  - Quirks: bridge class correction, `no_inc_mrrs` setup, MIPS-only MRRS clamp to 256, interrupt pin rewrite for several onboard devices, MSI enable quirk for one host bridge.
  - Config mapping: `pci_loongson_map_bus()` chooses CFG0 or CFG1 mappings, enforces per-platform device filtering via flags, and hides known nonexistent functions/devices.
  - Platform data: `struct loongson_pci_data` flags (`FLAG_CFG0`, `FLAG_CFG1`, `FLAG_DEV_FIX`, `FLAG_DEV_HIDDEN`) plus per-platform `pci_ops`.
- Dependencies: Uses generic PCI config readers/writers, OF PCI IRQ mapping fallback to legacy line values, and ACPI `pci_ecam_ops` integration when enabled.
- Integration role: Shared front-end for several Loongson host implementations, mostly specializing config-space address translation and platform/device quirks rather than full link/interrupt hardware management.
- Risks: Device-hiding rules are heuristic/platform-specific; CFG0 only supports conventional space while CFG1 is needed for extended config; OF and ACPI paths initialize `struct loongson_pci` differently, so tracing `bus->sysdata` handling matters.
- Study notes: Separate the file into two concerns: 1) early/final PCI fixups affecting discovered devices, and 2) config-window mapping logic for DT/ACPI host bridges. The ACPI path reuses ECAM infrastructure but overrides mapping through `cfg->priv`.
