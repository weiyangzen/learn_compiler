# Research: sources/bpf-next/drivers/mfd/ezx-pcap.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/ezx-pcap.c`
- Purpose: SPI MFD driver for Motorola PCAP2, exposing register I/O, IRQ fanout, and queued ADC conversions.
- Important symbols/config: exported register helpers `ezx_pcap_read/write/set_bits()`; custom IRQ chip maps PCAP internal sources onto a Linux IRQ base; ADC engine uses an 8-entry ring of `pcap_adc_request` and completion via the ADCDONE IRQ.
- Dependencies/integration: requires board-supplied `pcap_platform_data` for IRQ base, GPIO line, config flags, child subdevice list, and optional board init hook; child devices are created manually as `platform_device`s.
- Risks: driver sets a chained handler on `spi->irq` in probe but remove path does not explicitly clear that parent chained handler; IRQ masking state `pcap->msr` is updated asynchronously through workqueue writes, so ordering is hardware-sensitive.
- Study notes: ADC requests are strictly serialized; the queue stores callback/data and triggers the next conversion from the IRQ handler after freeing the completed request.
