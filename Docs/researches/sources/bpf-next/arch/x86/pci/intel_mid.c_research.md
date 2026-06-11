# Research: sources/bpf-next/arch/x86/pci/intel_mid.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/intel_mid.c`
- Purpose: special PCI backend for Intel MID/Moorestown/Lincroft/Langwell systems with mixed MMCONFIG/type-1 behavior, fixed BAR devices, and nonstandard IRQ/power handling.
- Important symbols: `fixed_bar_cap()`, `pci_device_update_fixed()`, `type1_access_ok()`, custom `pci_read`/`pci_write`, `intel_mid_pci_irq_enable()` / `_disable()`, `intel_mid_pci_init()`, and fixups for `d3hot_delay`, power-off sequencing, and immovable BARs.
- Dependencies/config: uses `raw_pci_ext_ops`, direct conf1, IO-APIC/GSI mapping, CPU model matching, ACPI noirq, Intel MID power API (`intel_mid_pwr_get_lss_id()`), and PCI fixup registration.
- Integration role: replaces generic root PCI ops on MID, ensures safe config access on buggy silicon, maps PCI INTx to IOAPIC IRQs, and teaches the PCI core that many SoC devices have fixed physical BARs and unusual power semantics.
- Risks/study notes: existence probing is safety-critical because bad type-1 accesses can hang early silicon. The file mixes transport-layer quirks and policy quirks, so reading it from top to bottom is the easiest way to understand MID PCI behavior.
