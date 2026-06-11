# Research: sources/bpf-next/drivers/mfd/ipaq-micro.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/ipaq-micro.c`
Purpose: companion-controller driver for the iPAQ h3xxx Atmel microcontroller, implementing its framing protocol over UART-like registers and exposing backlight, battery, key, touchscreen, and LED children.  
Important symbols/configuration: TX queueing in `ipaq_micro_tx_msg()`, receive state machine in `micro_process_char()`, ISR `micro_serial_isr()`, synchronous message completion, version/EEPROM probing, and child list `micro_cells`.  
Dependencies/integration: depends on machine-specific register layout from `mach/hardware.h`, platform MMIO resources and IRQ, plus child drivers named `"ipaq-micro-*"`; some symbols are exported for child use.  
Risks/study notes: protocol handling mixes interrupt context, synchronous completion, and a message queue; EEPROM string parsing is simple and assumes firmware formatting.
