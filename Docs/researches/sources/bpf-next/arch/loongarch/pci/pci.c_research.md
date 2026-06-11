# Research: sources/bpf-next/arch/loongarch/pci/pci.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/pci/pci.c`
- Purpose: generic LoongArch PCI helpers, config-space raw access, MCFG base calculation, MSI domain hookup, and device-specific fixups.
- Important symbols: `raw_pci_read/write()`, `mcfg_addr_init()`, `pcibios_device_add()`, `pcibios_alloc_irq()`, VGA fixup, and Loongson GPU DMA hang early/final fixups.
- Dependencies/integration: uses ACPI/MSI infrastructure, VGA arbitration, Loongson platform constants, and PCI fixup hooks.
- Risks: GPU DMA-hang workaround pokes MMIO registers based on probed device IDs and BARs; mistakes there are platform-specific and potentially display-breaking. `raw_pci_*` assumes the target bus already exists.
- Study notes: the dual early/final fixups disable then restore CRTC outputs around enumeration to avoid a hardware DMA hang.
