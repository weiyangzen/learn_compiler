# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-irq.h

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-irq.h`
- Purpose: declares interrupt-related register addresses, HW2/SW1/SW2 bit definitions, and the IRQ handler prototype.
- Integration role: shared by MMIO, firmware, I2C, and IRQ source files.
- Study note: these constants are part of the low-level interrupt ABI across the driver.
