# Research: sources/bpf-next/arch/x86/kernel/devicetree.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/devicetree.c`
Implements x86-specific device-tree ingestion for early boot, APIC/IOAPIC setup, PCI IRQ translation, and CE4100 platform probing. Important symbols include `initial_dtb`, `add_dtb()`, `x86_flattree_get_config()`, APIC setup helpers (`dtb_cpu_setup()`, `dtb_lapic_setup()`, `dtb_ioapic_setup()`), and `x86_of_pci_init()`. Dependencies are OF/FDT APIs, ACPI-disabled gating, APIC/ioapic registration, HPET setup, and optional PCI hooks. Integration role is DT-based hardware description fallback/alternative on x86 platforms; risks are early-memory remap correctness, sparse or malformed DT properties (APIC IDs, bus-range, resources), and mixed ACPI/DT boot paths. Study note: DT SMP parsing is only installed when ACPI is disabled and a populated OF tree exists.
