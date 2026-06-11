# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_bus.c

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_bus.c`
- Purpose: Custom `bus_type` and device/driver registration for VCHIQ child devices.
- Key symbols: `vchiq_bus_type`, `vchiq_device_register()/unregister()`, `vchiq_driver_register()/unregister()`.
- Dependencies: generic device model, DMA configuration via `of_dma_configure()`, VCHIQ-specific wrappers from exported headers.
- Integration role: allows VCHIQ-exposed services such as `"bcm2835-audio"` to bind like normal kernel devices even though firmware services are not self-describing.
- Risks/study notes: matching is simple name equality (`dev_name == drv->name`); no discovery protocol exists here, so parent code must create child devices explicitly.
