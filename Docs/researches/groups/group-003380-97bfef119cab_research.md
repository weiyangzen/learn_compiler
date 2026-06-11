## `sources/bpf-next/drivers/tty/serial/amba-pl010.c`
- Purpose: legacy AMBA PL010 UART driver layered on `serial_core`; manages up to `UART_NR` ports, optional console (`ttyAM`), and AMBA probe/remove lifecycle.
- Important symbols/config: `struct uart_amba_port` wraps `uart_port` plus `clk`, `amba_device`, platform hooks (`amba_pl010_data`); `amba_pl010_pops` wires core callbacks; `pl010_set_termios()` derives `LCRH/LCRM/LCRL/CR`; `CONFIG_SERIAL_AMBA_PL010_CONSOLE` enables console path and sysrq.
- Dependencies: Linux serial core, AMBA bus, clock API, TTY flip buffer, optional platform `set_mctrl()` callback for external GPIO-backed modem outputs the hardware lacks.
- Integration role: `pl010_probe()` allocates/devm-maps MMIO, grabs the UART clock, lazily registers the shared `uart_driver`, then `uart_add_one_port()` publishes the tty; IRQ path fans into RX/TX/modem-status helpers; suspend/resume delegates to `uart_suspend_port()`/`uart_resume_port()`.
- Risks/study notes: hardware lacks RI/DTR/RTS, so modem control is partial unless board code fills the gap; `pl010_disable_ms()` relies on direct cast instead of `container_of()`; termios programming is order-sensitive (`LCRM/LCRL` before `LCRH`); console path uses direct clock enable/disable around polled writes and assumes port indexing in `amba_ports[]` stays coherent.

## `sources/bpf-next/drivers/tty/serial/amba-pl011.c`
- Purpose: full-featured AMBA PL011/SBSA UART driver with vendor variants, DMA TX/RX, RS485, earlycon/console support, DT alias handling, and separate SBSA platform-driver entrypoint.
- Important symbols/config: `vendor_data` describes register layout/quirks (`reg_offset`, `fr_*`, `oversampling`, `skip_ibrd_fbrd`, `set_uartclk_rate`, etc.); `struct uart_amba_port` adds interrupt mask, FIFO size, RS485 hrtimers/state, optional DMA state; `amba_pl011_pops` and `sbsa_uart_pops` split normal vs fixed-option SBSA behavior.
- Dependencies: serial core, AMBA bus, platform bus for SBSA, DMAengine, pinctrl PM, clk API, OF/ACPI/SPCR early console plumbing, optional `amba_pl011_data` platform DMA filter hooks.
- Integration role: probe chooses a `vendor_data`, maps resources, configures access width (`UPIO_MEM`/`UPIO_MEM32`), registers shared `ttyAMA`, and exposes console/earlycon paths; runtime IRQ handling arbitrates PIO vs DMA RX/TX, modem events, and RS485 state transitions; suspend/resume is delegated through uart core.
- Risks: very stateful concurrency between IRQs, DMA callbacks, timers, and RS485 hrtimers; vendor errata/workaround paths materially change semantics (`inv_fr`, CTS-event workaround, QDF2400 E44, split `LCRH`); enumeration can become unpredictable when DT mixes aliased and non-aliased serial nodes; TX DMA intentionally avoids very small transfers and the last byte, so behavior depends on FIFO depth and flow-control edge cases.
- Study notes: key control flow is `pl011_startup()`/`pl011_enable_interrupts()`, `pl011_int()`, `pl011_set_termios()`, DMA helpers under `CONFIG_DMA_ENGINE`, and console/earlycon setup (`pl011_console_match()`, `pl011_early_console_setup()`).

## `sources/bpf-next/drivers/tty/serial/apbuart.c`
- Purpose: GRLIB APBUART serial driver using `serial_core`, with optional console on `ttyS`, DT-based static discovery, and simple IRQ-driven RX/TX.
- Important symbols/config: register access and status/control bits come from `apbuart.h`; `grlib_apbuart_ports[]` and `grlib_apbuart_nodes[]` are prefilled by `grlib_apbuart_configure()` before platform probing; `grlib_apbuart_ops` is the uart-ops table.
- Dependencies: Open Firmware node scanning (`for_each_matching_node`), platform driver binding, serial core, TTY flip buffer; hardware-specific flow control is treated as always handled in silicon.
- Integration role: init scans matching DT nodes, ioremaps each MMIO region, infers FIFO size with `apbuart_scan_fifo_size()`, registers the uart driver, then platform probe matches device nodes back to the prebuilt port table and calls `uart_add_one_port()`.
- Risks: old DT parsing conventions (`freq`, `ampopts`, custom `amba_prom_registers`) and manual `ioremap()`/global arrays make this driver less self-contained than newer devm-based drivers; `apbuart_request_port()` has unreachable trailing code; no break transmit support and modem control is effectively stubbed; FIFO-size probing temporarily manipulates TX state and assumes exclusive hardware access.
- Study notes: the design is unusual because resource discovery happens globally in `grlib_apbuart_configure()` rather than per-device in probe.

## `sources/bpf-next/drivers/tty/serial/apbuart.h`
- Purpose: hardware definition header for GRLIB APBUART; supplies register layout, status/control bit masks, and raw MMIO access macros consumed by `apbuart.c`.
- Important symbols/config: `struct grlib_apbuart_regs_map`, `struct amba_prom_registers`, `UART_STATUS_*`, `UART_CTRL_*`, and helper macros like `UART_GET_CHAR()`, `UART_PUT_CTRL()`, `UART_RX_DATA()`, `UART_TX_READY()`.
- Dependencies: only `asm/io.h`; all accessors use `__raw_readl/__raw_writel`, so ordering/endian assumptions are pushed to the platform.
- Integration role: effectively the ABI contract between the driver and the APBUART block; also exposes `UART_NR` and a file-scope `grlib_apbuart_port_nr` used by the C file.
- Risks/study notes: raw accessors omit stronger barriers; `grlib_apbuart_port_nr` is defined in the header rather than declared `extern`, which is safe here only because the header appears intended for a single C user.

## `sources/bpf-next/drivers/tty/serial/ar933x_uart.c`
- Purpose: driver for the Atheros AR933x built-in UART, including GPIO-backed modem control and GPIO-assisted RS485 half-duplex support, published as `ttyATH`.
- Important symbols/config: `struct ar933x_uart_port` adds cached interrupt-enable state (`ier`), baud limits, clock handle, modem GPIO bundle, and optional RTS GPIO; baud generation is based on `scale`/`step` via `ar933x_uart_get_baud()` and `ar933x_uart_get_scale_step()`; `CONFIG_SERIAL_AR933X_CONSOLE` enables console and poll hooks.
- Dependencies: platform bus, OF alias `serial`, clock API, `serial_mctrl_gpio`, TTY/serial core, optional RS485 GPIO handling through `gpiod_set_value()`.
- Integration role: probe resolves line number from DT alias, maps registers, enables the UART clock, computes supported baud range, initializes modem/RS485 GPIOs, and registers the port with serial core; IRQ path acknowledges separate RX-valid and TX-empty sources; console path uses direct polled MMIO.
- Risks: half-duplex RS485 is implemented in software by disabling RX interrupts, toggling RTS GPIO, waiting for TX completion, flushing RX FIFO, then restoring RX, so timing depends on GPIO and busy-wait loops; the driver only supports `CS8` and one stop bit; if no `rts-gpio` is present RS485 is silently downgraded; clock remains enabled for the device lifetime after probe.
- Study notes: follow `ar933x_uart_set_termios()`, `ar933x_uart_tx_chars()`, and `ar933x_uart_interrupt()` to understand the whole runtime model.

## `sources/bpf-next/drivers/tty/serial/arc_uart.c`
- Purpose: minimal ARC on-chip UART driver for `ttyARC`, with dynamic TX-interrupt enablement, simple RX/TX handling, OF-based discovery, and early console support.
- Important symbols/config: word-aligned 8-bit register definitions (`R_DATA`, `R_STS`, `R_BAUDL`, `R_BAUDH`), status/IRQ bits (`RXIENB`, `TXIENB`, `RXEMPTY`, `TXEMPTY`), `struct arc_uart_port`, and `arc_serial_pops`.
- Dependencies: platform driver + OF resources (`clock-frequency`, `current-speed`, `serial` alias), serial core, TTY layer, optional console/earlycon.
- Integration role: probe maps MMIO, pulls the clock and boot baud from DT, fills the static `arc_uart_ports[]`, and registers each port with serial core; IRQ handler demultiplexes RX and TX from one status register and toggles TX interrupts on demand.
- Risks: `arc_serial_set_termios()` calculates the requested `baud` but programs the divisor from `uart->baud` (boot/DT speed), so runtime baud changes appear ineffective; `arc_serial_poll_getchar()` waits on `RXEMPTY` in a way that looks inverted relative to the register semantics; no real modem-control, break transmit, or hardware flow control support.
- Study notes: the driver is intentionally small; the core behavior is in `arc_serial_tx_chars()`, `arc_serial_rx_chars()`, and the ISR state-machine comment block.

## `sources/bpf-next/drivers/tty/serial/atmel_serial.c`
- Purpose: large Atmel AT91 USART/UART driver supporting PIO, PDC, DMA, FIFOs, RS485, ISO7816, modem GPIOs, suspend/wakeup handling, console/earlycon, and multiple naming modes (`ttyAT` or `ttyS` depending on config).
- Important symbols/config: `struct atmel_uart_port` carries clocks, DMA/PDC buffers and channels, tasklets, RX ring, modem GPIOs, FIFO thresholds, suspend bookkeeping, and function pointers selecting RX/TX backend (`prepare_*`, `schedule_*`, `release_*`); `atmel_pops` is the serial-core interface; DT booleans `atmel,use-dma-rx/tx` and property `atmel,fifo-size` materially change behavior.
- Dependencies: serial core, clk/gclk APIs, DMAengine, Atmel PDC registers, mctrl GPIO helper, platform-device parent/MFD wrapper, OF aliases, PM/wakeup framework, console and earlycon support.
- Integration role: probe borrows resources from the parent USART MFD device, chooses a free static port, enables clocks, detects FIFO/IP capabilities, initializes RS485/GPIO state, allocates RX buffering, then registers the port; startup configures IRQs, tasklets, optional DMA/PDC, FIFO thresholds, and timeout handling; interrupt handling splits into receive/status/transmit helpers and defers heavy RX/TX work to tasklets.
- Risks: this is the most stateful file in the set, with many mode combinations and suspend interactions; half-duplex RS485 and ISO7816 both alter TX completion semantics (`tx_done_mask`, `hd_start_rx`); GCLK vs peripheral-clock baud generation, FIFO thresholds, and USART-vs-UART feature detection are all hardware-version sensitive; pending IRQ state is latched during suspend and replayed on resume, so ordering bugs here would be subtle.
- Study notes: read `atmel_set_ops()` first to know which backend is active, then `atmel_startup()`, `atmel_interrupt()`, `atmel_set_termios()`, and the DMA/PDC helpers; `atmel_get_ip_name()` is the visible hardware-capability classifier.

## `sources/bpf-next/drivers/tty/serial/atmel_serial.h`
- Purpose: register/bitfield header for the Atmel USART/UART block, including classic control/status registers plus FIFO, timeout, ISO7816, and version-identification fields.
- Important symbols/config: `ATMEL_US_CR/MR/IER/CSR/BRGR/RTOR/TTGR/FMR/...`, field helpers via `FIELD_PREP/FIELD_GET`, mode encodings (`NORMAL`, `RS485`, `HWHS`, `ISO7816_T0/T1`), fractional baud support (`ATMEL_US_FP_MASK/OFFSET`), FIFO threshold macros, and IP identification registers (`ATMEL_US_NAME`, `ATMEL_US_VERSION`).
- Dependencies: only `<linux/bitfield.h>`; this file is the register ABI description that the C driver builds on.
- Integration role: enables the driver to write readable register code rather than open-coded constants, especially for mode programming and FIFO threshold setup in `atmel_serial.c`.
- Risks/study notes: several registers/fields are variant-specific (`ATMEL_US_RTOR` vs `ATMEL_UA_RTOR`, FIFO registers, fractional baud fields), so correct interpretation depends on the capability detection done in the C driver rather than the header alone.
