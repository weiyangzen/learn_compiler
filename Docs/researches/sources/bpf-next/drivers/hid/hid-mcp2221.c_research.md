# Research: sources/bpf-next/drivers/hid/hid-mcp2221.c

Source group: `group-001863-a91825a87fa8`
Grouped report: `Docs/researches/groups/group-001863-a91825a87fa8_research.md`

## `sources/bpf-next/drivers/hid/hid-mcp2221.c`
- Purpose: HID driver for MCP2221A, exposing it as a USB-I2C master plus optional GPIO and IIO ADC/DAC interfaces.
- Important symbols/config: module params `gpio_mode_enforce` and `i2c_clk_freq`; `struct mcp2221` centralizes HID buffers, request state, I2C adapter, GPIO chip, delayed IIO init, and optional ADC/DAC state.
- Dependencies: HID core, I2C core, GPIOLIB, optional IIO, completions/mutexes, and report decoding in `mcp2221_raw_event()`.
- Integration role: probe starts HID I/O, sets the MCP2221 I2C clock divisor, registers a Linux `i2c_adapter`, optionally registers GPIO lines, and optionally schedules delayed SRAM/flash reads to surface ADC/DAC channels as IIO devices.
- Protocol shape: all commands are synchronous through `mcp_send_data_req_status()`, with `raw_event` parsing multiple response families (`I2C_*`, `GPIO_*`, SRAM, flash) and storing results into `status`, `rxbuf`, `mode[]`, ADC, and DAC fields.
- Risks: `mcp_set_i2c_speed()` always returns `0` even when the request failed, so probe cannot reliably detect speed setup failure; `mcp_gpio_direction_output()` ignores the return value from `mcp_gpio_set()`; `mcp2221_check_gpio_pinfunc()` and `devm_iio_device_register()` results are not checked by callers; `mcp_init_work()` uses a function-local `static int retries`, which is shared across devices and invocations.
- Study notes: split the file into three layers when reading: HID RPC helpers, I2C/SMBus transaction emulation, then optional GPIO/IIO frontends. The `raw_event` decoder is the authoritative map for how status bytes are interpreted.
