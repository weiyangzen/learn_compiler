# Research: sources/bpf-next/drivers/mfd/ioc3.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/ioc3.c`
Purpose: SGI IOC3 MFD driver that maps one PCI multifunction ASIC into UARTs, keyboard, Ethernet, 1-wire, RTC, LEDs, etc., with a custom IRQ domain for internal interrupt lines.  
Important symbols/configuration: `ioc3_priv_data`, custom `irq_chip` and domain ops, board-specific setup functions keyed by subsystem ID, and per-function MFD cell/resource tables using offsets into `struct ioc3`.  
Dependencies/integration: heavy PCI and SGI platform coupling (`asm/sn/ioc3.h`, bridge `map_irq`), child drivers like `"ioc3-serial8250"`, `"ioc3-eth"`, `"ioc3-kbd"`, `"sgi_w1"`, and RTC/LED drivers.  
Risks/study notes: board detection chooses very different subdevice layouts; cleanup path manually tears down IRQ domain/fwnode and is worth tracing carefully.
