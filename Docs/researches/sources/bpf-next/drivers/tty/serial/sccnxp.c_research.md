# Research: sources/bpf-next/drivers/tty/serial/sccnxp.c

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/sccnxp.c`
- Purpose: standalone serial driver for older NXP/Philips SCC/SCN UART families on a platform bus, with optional console and optional polling mode.
- Important symbols/configuration: `struct sccnxp_chip` captures per-variant limits and quirks; `baud_std[]` is the discrete baud-rate table; `struct sccnxp_port` owns the `uart_driver`, per-line `uart_port`s, IMR shadow, timer/poll state, and platform data. Register access is direct MMIO via `readb/writeb` with required inter-cycle `ndelay()`.
- Key mechanics: `sccnxp_set_baud()` either programs timer-based divisors or chooses the closest table entry; RX/TX are interrupt-driven through ISR bits multiplexed per channel; platform data controls modem GPIO mapping and polling interval.
- Dependencies: serial core, platform bus/resource helpers, optional console support, clock and regulator frameworks, `serial-sccnxp` platform data.
- Integration role: unlike SC16IS7xx, this file is self-contained: it registers its own `uart_driver`, adds all ports, and handles chip/board integration directly.
- Risks: driver-private `uart_driver` registration per device instance is unusual and couples lifecycle tightly to probe/remove; `uart_add_one_port()` return values in the loop are ignored; polling mode uses a timer instead of threaded work, so RX/TX latency is board-data dependent; modem-control behavior depends heavily on external `pdata.mctrl_cfg`.
- Study notes: follow `sccnxp_probe()` for setup, then `sccnxp_handle_events()` for runtime dispatch. The baud logic is worth studying because it mixes table-based and timer-derived programming.
