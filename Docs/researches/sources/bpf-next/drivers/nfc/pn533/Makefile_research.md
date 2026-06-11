# Research: sources/bpf-next/drivers/nfc/pn533/Makefile

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/pn533/Makefile`
- Purpose: object layout for PN533 transport modules and the shared core.
- Important symbols/config: `pn533_usb-objs`, `pn533_i2c-objs`, `pn532_uart-objs`, and `obj-$(CONFIG_...)` rules.
- Dependencies: matching Kconfig symbols.
- Integration role: builds `pn533.o` plus one transport object per enabled bus.
- Risks: none beyond standard build wiring.
- Study notes: transport modules are extremely thin because most logic lives in `pn533.c`.
