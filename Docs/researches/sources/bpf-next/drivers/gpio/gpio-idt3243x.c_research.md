# Research: sources/bpf-next/drivers/gpio/gpio-idt3243x.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-idt3243x.c`
- Purpose: GPIO plus interrupt-controller driver for IDT/Renesas 79RC3243x.
- Important symbols/configuration: `struct idt_gpio_ctrl` holds separate PIC and GPIO register bases plus `mask_cache`; `idt_gpio_dispatch()` reads PIC pending bits, masks out cached-disabled lines, and forwards to per-line virqs; only level-triggered IRQ types are accepted.
- Dependencies/integration: OF platform driver (`idt,32434-gpio`); uses `gpio_generic_chip_init()` for data/dir access and optional `interrupt-controller` property to enable irqchip setup with a parent IRQ and separate `"pic"` resource.
- Risks/study notes: ACK writes `~BIT(hwirq)` to `IDT_GPIO_ISTAT`, which is hardware-specific and worth validating against register semantics; pending dispatch uses `irq_find_mapping()` rather than domain helper; IRQ mode support is limited to levels.
