# Research: sources/bpf-next/drivers/gpio/gpio-pci-idio-16.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-pci-idio-16.c`
Thin PCI transport wrapper for the shared ACCES PCI-IDIO-16 regmap GPIO core declared in `gpio-idio-16.h`. This file mainly defines the BAR2 I/O-port regmap access policy, marks register `0x2` as precious, describes input-only IRQ lines 16-31 through `regmap_irq`, and passes everything into `devm_idio_16_regmap_register()`. Integration therefore depends heavily on the external core implementation not shown here; the visible study focus is how little board-specific code is needed once regmap access tables and IRQ descriptors are established.
