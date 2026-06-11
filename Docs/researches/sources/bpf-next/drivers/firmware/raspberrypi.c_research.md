# Research: sources/bpf-next/drivers/firmware/raspberrypi.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/raspberrypi.c`
- Purpose: Raspberry Pi firmware property-channel driver over mailbox, plus discovery of companion hwmon/clock devices.
- Important symbols: `struct rpi_firmware`, synchronous transaction path `rpi_firmware_transaction()`, exported helpers `rpi_firmware_property_list()` and `rpi_firmware_property()`, lifetime APIs `rpi_firmware_get()/put()`.
- Dependencies/integration: mailbox framework, DMA-coherent buffers for mailbox payloads, DT lookup by `"raspberrypi,bcm2835-firmware"`, and consumer-facing exported symbols in `soc/bcm2835/raspberrypi-firmware.h`.
- Behavior: constructs a firmware packet with header and trailing end tag, sends it on mailbox channel 8, waits up to one second, copies results back, and optionally registers `raspberrypi-hwmon` and `raspberrypi-clk` platform devices.
- Risks: transactions serialize through a global mutex; payloads are allocated with `GFP_ATOMIC` in `property_list()`. Timeout handling only warns once. Global `rpi_hwmon`/`rpi_clk` pointers imply single-instance assumptions.
- Study notes: this is a simple synchronous RPC wrapper; the exported get/put interface is the main reuse point for other drivers.
