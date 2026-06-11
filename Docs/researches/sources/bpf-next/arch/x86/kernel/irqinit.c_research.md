# Research: sources/bpf-next/arch/x86/kernel/irqinit.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/irqinit.c`
- Purpose: arch IRQ bootstrap, including initial vector-to-IRQ mappings, ISA PIC setup, per-CPU IRQ stack allocation, and final IDT/APIC gate setup.
- Important state/functions: per-CPU `vector_irq` initialized to `VECTOR_UNUSED`, `init_ISA_irqs()`, `init_IRQ()`, and `native_init_IRQ()`.
- Initialization flow: seeds ISA vectors on CPU0, allocates the current CPU IRQ stack, calls platform IRQ init hooks, optionally completes FRED exception setup, installs IDT APIC/IRQ gates when not using FRED, assigns LAPIC system vectors, and requests the cascade IRQ when only legacy PIC routing is present.
- Dependencies/integration: sits between generic x86 init hooks (`x86_init.irqs.*`), `legacy_pic`, IDT setup, LAPIC vector assignment, ACPI/OF IOAPIC discovery, and optional FRED support.
- Study note: this file is the glue that ties legacy PIC assumptions, vector tables, and modern APIC/FRED entry machinery into one boot-time sequence.
