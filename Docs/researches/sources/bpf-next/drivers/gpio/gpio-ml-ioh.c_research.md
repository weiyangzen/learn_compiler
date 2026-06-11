# Research: sources/bpf-next/drivers/gpio/gpio-ml-ioh.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ml-ioh.c`
- Purpose: PCI GPIO+IRQ driver for ML-IOH hardware, exposing 8 banks with per-bank GPIO chips and generic IRQ chips.
- Important symbols/configuration: `struct ioh_regs` register layout; `num_ports[]` per bank; save/restore helpers for suspend; IRQ mode encoding in `IOH_*`; `ioh_gpio_alloc_generic_chip()`.
- Dependencies/integration: PCI BAR1 MMIO; eight `gpio_chip` instances are allocated in one array and registered with `devm_gpiochip_add_data()`; IRQ descriptors are dynamically allocated per bank and fed into generic irq chips.
- Risks/study notes: parent IRQ handler walks all 8 banks and dispatches per-bank Linux IRQ numbers; suspend/resume assume `drvdata` points at the first element of the bank array and then iterate forward; this driver mixes GPIO and IRQ setup manually rather than using `gpio_irq_chip`.
