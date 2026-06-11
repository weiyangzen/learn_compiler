# Research: sources/bpf-next/drivers/input/touchscreen/apple_z2.c

Source group: `group-002032-261fe5c0923c`
Grouped report: `Docs/researches/groups/group-002032-261fe5c0923c_research.md`

## `sources/bpf-next/drivers/input/touchscreen/apple_z2.c`
- Purpose: SPI driver for Apple Z2 touchscreens/Touch Bar devices, including mandatory firmware upload and runtime multitouch packet parsing.
- Important symbols/config:
  - Firmware format markers: `APPLE_Z2_FW_MAGIC`, load commands `LOAD_COMMAND_*`, HBPP blob header types.
  - `struct apple_z2` tracks SPI buffers, reset GPIO, input device, firmware name, boot completion, and packet counter parity.
  - `apple_z2_parse_touches()` interprets firmware-defined finger records into MT slots and width/orientation/touch-major fields.
- Dependencies/integration:
  - Uses SPI, firmware loading, GPIO reset, input MT, touchscreen property parsing, IRQs, and PM suspend/resume.
  - Probe allocates TX/RX buffers, requests IRQ initially disabled, reads `firmware-name`, sets up MT-capable input device, waits for reset completion, then boots the controller.
- Runtime behavior:
  - Boot path asserts reset, waits for an IRQ, uploads firmware blob-by-blob, optionally inserts a calibration blob from `apple,z2-cal-blob`, then starts normal packet reads.
  - IRQs mean different things depending on `booted`: boot completion before upload, packet availability afterward.
- Risks:
  - `apple_z2_read_packet()` trusts packet length derived from device data and reads that many bytes into a fixed 4000-byte `rx_buf`; there is no visible bounds check against buffer size.
  - Firmware parser treats malformed files as recoverable only through reset/reboot assumptions; there is no strong validation before partial upload.
  - `spi_get_device_id(spi)->driver_data` is used for the input name, so matching depends on a populated SPI ID table path.
- Study notes: this is firmware-loader-first hardware support, very different from the simpler register-driven controllers elsewhere in the manifest.
