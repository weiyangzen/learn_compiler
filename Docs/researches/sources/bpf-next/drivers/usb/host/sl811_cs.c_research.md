# Research: sources/bpf-next/drivers/usb/host/sl811_cs.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/sl811_cs.c`
PCMCIA/CardBus glue that exposes an SL811 CF card as a singleton platform device for `sl811-hcd`, using fixed `sl811_platform_data`, static `resources[]`, and `sl811_hc_init()` to populate IRQ and two I/O-port resources. Its dependencies are PCMCIA config helpers plus the exported `sl811h_driver`; integration is intentionally thin, with probe/config enabling the card, then `platform_device_register()` triggering the HCD probe. Main risks are global singleton state (`platform_dev`/`resources`), minimal validation, no true reset hook, and cleanup behavior that assumes only one attached adapter at a time.
