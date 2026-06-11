# Research: sources/bpf-next/drivers/platform/x86/intel/int0002_vgpio.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int0002_vgpio.c`
- Purpose: fake GPIO controller for ACPI `INT0002`, translating PMC PME wake events into a gpiolib/ACPI interrupt source.
- Important symbols: single meaningful GPIO line `GPE0A_PME_B0_VIRT_GPIO_PIN`, custom immutable irqchip, direct shared IRQ handler reading/writing GPE registers at fixed I/O ports.
- Dependencies/integration: ACPI wakeup handler, gpiolib-acpi, Bay Trail/Cherry Trail SoC helpers.
- Risks/study notes: not a real GPIO device; suspend logic delays `enable_irq_wake()` until s2idle-style suspend because parent IRQ is often shared with ACPI GPE.
