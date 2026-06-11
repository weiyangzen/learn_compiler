# Research: sources/bpf-next/drivers/tty/serial/max310x.c

Source group: `group-003383-efe26ac21a60`
Grouped report: `Docs/researches/groups/group-003383-efe26ac21a60_research.md`

## `sources/bpf-next/drivers/tty/serial/max310x.c`
- Purpose: Shared driver for Maxim MAX3107/3108/3109/MAX14830 multiport UARTs over SPI or I2C, with regmap-backed register access, GPIO exposure, RS485 support, and per-port serial core integration.
- Important symbols: `struct max310x_port`, `struct max310x_one`, per-variant `max310x_devtype`, interface config `max310x_if_cfg`, detection `max310x_detect()`, clock setup `max310x_set_ref_clk()`, RX/TX handlers, threaded IRQ `max310x_ist()`.
- Dependencies/configuration: Uses regmap heavily; supports both SPI and I2C transports with distinct extended-register handling. Optional GPIO controller under `CONFIG_GPIOLIB`. DT match table selects device variant. Uses global `max310x_lines` bitmap for serial line allocation.
- Integration role: Transport probe builds one regmap per UART subport, `max310x_probe()` resets/checks hardware, configures reference clock/PLL, allocates line numbers, registers each `uart_port`, and requests one shared threaded IRQ for the device.
- Risks: RX handling has two paths; the batched fast path intentionally sacrifices per-character status precision except overrun. Line bitmap allocation is global across devices and variants. Driver initialization error paths are intricate because UART ports, clock enable, IRQ, and optional GPIO all have to unwind correctly.
- Study notes: Clock programming is a core part of this driver. `max310x_set_ref_clk()` searches PLL prediv/multiplier combinations to minimize baud error, then `max310x_set_baud()` uses integer+fractional BRG programming per port.
