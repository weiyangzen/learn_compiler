# Research: sources/bpf-next/arch/x86/kernel/apic/io_apic.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/io_apic.c`
- Purpose: full IO-APIC subsystem: discovery, MMIO access, IRQ/GSI routing, irqdomain allocation, startup/ack/mask/unmask flows, timer routing quirks, save/restore, and hotplug registration.
- Important symbols/config:
  global topology/state: `ioapics[]`, `nr_ioapics`, `gsi_top`, `mp_irqs[]`, `mp_irq_entries`, `ioapic_is_disabled`, `ioapic_i8259`;
  per-IRQ state: `struct mp_chip_data` with `irq_2_pin`, cached RTE, polarity/trigger metadata, refcount;
  irq chips: `ioapic_chip`, `ioapic_ir_chip`, `lapic_chip`;
  irqdomain ops: `mp_ioapic_irqdomain_ops`.
- Key flows:
  `mp_register_ioapic()` validates/registers an IOAPIC and GSI range;
  `setup_IO_APIC()` creates irqdomains, sets IDs, syncs arbitration, maps pins, initializes traps, and runs timer probing;
  `ioapic_ack_level()` handles level-triggered EOIs and remote-IRR errata workarounds;
  `mp_irqdomain_alloc()/activate()` preconfigure and program RTEs from parent MSI/vector routing.
- Dependencies: local APIC/vector layer, IRQ core and hierarchical irqdomains, ACPI/MP tables, legacy PIC, interrupt remapping, memblock/fixmap mapping, PCI/MSI, timer/RTC code.
- Integration role: bridge from platform GSIs and legacy ISA/PCI wiring into Linux IRQ descriptors and vector/MSI routing. It is the main non-MSI external interrupt path on APIC systems.
- Risks/study notes: many BIOS/firmware workaround paths, especially timer routing and APIC ID conflicts; legacy IRQ sharing and ExtINT handling are fragile; remote-IRR clearing and migration logic are hardware-sensitive and easy to regress.
