## `sources/bpf-next/drivers/tty/serial/jsm/jsm_tty.c`
- Purpose: `uart_ops`/TTY glue for JSM multiport serial boards. It bridges Linux serial core to board-specific firmware ops in `struct board_ops`, manages per-channel open/close, RX delivery, carrier state, and queue-based flow control.
- Important symbols: `jsm_ops`, `jsm_tty_init()`, `jsm_uart_port_init()`, `jsm_remove_uart_port()`, `jsm_input()`, `jsm_carrier()`, `jsm_check_queue_flow_control()`, global `linemap` for serial line allocation.
- Dependencies/configuration: Relies heavily on `ch->ch_bd->bd_ops` callbacks such as `uart_init`, `param`, `assert_modem_signals`, `copy_data_from_queue_to_uart`, `disable_receiver`, `enable_receiver`. Uses tty flip-buffer APIs and serial core `uart_add_one_port()`.
- Integration role: Board init allocates `struct jsm_channel`, maps UART address windows, then registers `uart_port`s. RX data is staged in driver-owned ring buffers (`ch_rqueue`, `ch_equeue`) and drained into tty buffers by `jsm_input()`.
- Risks: `jsm_tty_open()` overwrites `channel->ch_flags = 0` after using `CH_OPENING`, so any concurrently meaningful flags would be lost. Error-queue allocation failure leaks earlier `ch_rqueue`. `jsm_tty_tx_empty()` always reports empty. Line allocation uses a global bitmap with no visible locking. `jsm_input()` dereferences `uart_port.state->port`/`tty` assuming a live state.
- Study notes: Flow control logic is notable: below 256 bytes free it either disables RX interrupts (`CRTSCTS`) or emits repeated XOFF (`IXOFF`); above half-queue free it reenables RX or sends XON.

## `sources/bpf-next/drivers/tty/serial/kgdboc.c`
- Purpose: KGDB-over-console transport. It multiplexes the kernel debugger onto a polling-capable console TTY, with optional KDB keyboard input and optional early console support.
- Important symbols: global state `configured`, `config`, `kgdboc_io_ops`; lifecycle helpers `configure_kgdboc()`, `cleanup_kgdboc()`, `kgdboc_probe()`, `init_kgdboc()`, `exit_kgdboc()`, module param setter `param_set_kgdboc_var()`.
- Dependencies/configuration: Uses KGDB/KDB core (`kgdb_register_io_module`, `kgdb_connected`), console iteration under SRCU, platform driver/device for deferred probing, and `CONFIG_KDB_KEYBOARD` / `CONFIG_KGDB_SERIAL_CONSOLE` feature blocks. Early-console path adds `early_param("ekgdboc", ...)` and `early_param("kgdboc_earlycon", ...)`.
- Integration role: Finds a polling TTY driver via `tty_find_polling_driver()`, matches it to a registered console, then exposes `read_char`/`write_char` to KGDB. Keyboard reset after KDB exit is deferred NMI-safe via `irq_work` then normal workqueue.
- Risks: Configuration is global singleton state guarded by `config_mutex`; multi-device semantics are intentionally avoided. Behavior differs between kernel-command-line configuration and sysfs reconfiguration. Early console retention hooks console `exit()` and depends on careful boot ordering.
- Study notes: Good example of kernel debug plumbing: late probing converts `-ENODEV` to `-EPROBE_DEFER`, and earlycon support warns if still attached to a boot console after regular consoles should have taken over.

## `sources/bpf-next/drivers/tty/serial/lantiq.c`
- Purpose: Serial driver for Lantiq/Intel ASC UART blocks, including normal serial ports, console support, and earlycon support.
- Important symbols: `struct ltq_uart_port`, `struct ltq_soc_data`, `lqasc_pops`, `lqasc_probe()`, IRQ handlers `lqasc_tx_int()`, `lqasc_rx_int()`, `lqasc_err_int()`, shared-IRQ path `lqasc_irq()`.
- Dependencies/configuration: Platform/DT driven via `ltq_asc_match`; SoC-specific IRQ wiring comes from `soc_data_lantiq` vs `soc_data_intel`. Uses clocks `"freq"` and `"asc"` or legacy Lantiq clock helpers. Console code is under `CONFIG_SERIAL_LANTIQ_CONSOLE`.
- Integration role: Probe picks line number from DT alias or fallback heuristic, wires MMIO and clocks, then registers with serial core. TX/RX/error handling is mostly direct register manipulation around FIFO and status bits.
- Risks: `lqasc_rx_int()` holds `ltq_port->lock` while calling `lqasc_rx_chars()`, which itself pushes flip buffers; that is functional but broad lock coverage. `lqasc_rx_chars()` calls `tty_flip_buffer_push()` once inside the RX loop and again after the loop if any character was read, which is unusual and may be inefficient. `lqasc_stop_tx()`, `lqasc_set_mctrl()`, and `lqasc_break_ctl()` are stubs.
- Study notes: Termios handling is conventional but hardware-specific: divider is derived from `uart_get_divisor()`, then halved minus one because the ASC uses an additional fixed divide-by-2 path.

## `sources/bpf-next/drivers/tty/serial/liteuart.c`
- Purpose: LiteX LiteUART serial driver supporting either interrupt-driven I/O or timer-based polling fallback, plus console/earlycon.
- Important symbols: `struct liteuart_port`, CSR offsets `OFF_*`, event bits `EV_TX`/`EV_RX`, `liteuart_interrupt()`, `liteuart_timer()`, `liteuart_probe()`, xarray `liteuart_array`.
- Dependencies/configuration: Uses LiteX CSR helpers `litex_read8()`/`litex_write8()`, serial core, DT compatible `"litex,liteuart"`, and optional console under `CONFIG_SERIAL_LITEUART_CONSOLE`. Port numbering is allocated from an `xarray`.
- Integration role: Probe maps registers, optionally grabs IRQ, allocates line number via alias or free slot, and registers a `uart_port`. Startup requests IRQ when possible; otherwise it arms a polling timer that reuses the interrupt handler path.
- Risks: `liteuart_timer()` calls `liteuart_interrupt(0, port)` but the IRQ handler expects `struct liteuart_port *`; that looks type-inconsistent and likely wrong. `liteuart_shutdown()` frees IRQ with `free_irq(port->irq, port)` although request used `uart` as `dev_id`. `liteuart_tx_empty()` only checks “not full”, not true empty.
- Study notes: The driver is minimal because hardware lacks modem control and baud programming registers; `set_termios()` only updates timeout/baud bookkeeping in the serial core.

## `sources/bpf-next/drivers/tty/serial/lpc32xx_hs.c`
- Purpose: High-speed UART driver for NXP LPC32xx SoCs, with console support and platform-device registration for up to three ports.
- Important symbols: `struct lpc32xx_hsuart_port`, register helpers/macros `LPC32XX_HSUART_*`, RX/TX helpers `__serial_lpc32xx_rx()` / `__serial_lpc32xx_tx()`, IRQ handler `serial_lpc32xx_interrupt()`, termios path `serial_lpc32xx_set_termios()`.
- Dependencies/configuration: Platform/DT compatible `"nxp,lpc3220-hsuart"`, external helper `lpc32xx_loopback_set()`, serial core, and console support under `CONFIG_SERIAL_HS_LPC32XX_CONSOLE`.
- Integration role: Probe assigns global slot from `uarts_registered`, sets loopback mode by default, and registers each MMIO port. Startup flushes FIFOs, resets latched interrupts, programs control/rate registers, then requests IRQ and enables RX/error interrupts.
- Risks: Port indexing depends on probe order through global `uarts_registered`, not DT aliasing. `serial_hs_lpc32xx_probe()` increments `uarts_registered` before `uart_add_one_port()` succeeds and does not roll back on failure. `serial_lpc32xx_set_termios()` forces 8N1 and masks out multiple termios features by design.
- Study notes: The hardware divisor search in `__serial_get_clock_div()` is a local approximation loop around a base divider; useful if tracing exact baud error behavior.

## `sources/bpf-next/drivers/tty/serial/ma35d1_serial.c`
- Purpose: Nuvoton MA35D1 UART driver with full MMIO UART ops, console support, suspend/resume state save for console port 0, and DT-based multiport registration.
- Important symbols: `struct uart_ma35d1_port`, register definitions `MA35_*`, interrupt path `ma35d1serial_interrupt()`, RX/TX helpers `receive_chars()` / `transmit_chars()`, `ma35d1serial_set_termios()`, console helpers.
- Dependencies/configuration: DT compatible `"nuvoton,ma35d1-uart"`, clock from `of_clk_get()`, console gated by `CONFIG_SERIAL_NUVOTON_MA35D1_CONSOLE`. Uses standard serial core RS-232 semantics plus optional hardware flow control via `UART_MCR_AFE`.
- Integration role: Probe resolves serial alias to fixed global slot in `ma35d1serial_ports[]`, ioremaps registers, enables clock, gets IRQ, and registers the `uart_port`. Runtime config drives FIFO reset, IRQ enable bits, timeout register, and modem/flow-control state.
- Risks: Probe special-cases `line != 0` when setting `uartclk`; port 0 appears to rely on console clock assumptions and may behave differently. `probe()` frees IRQ in `err_free_irq` even though IRQ is only requested in `startup()`. Console setup parses DT `"reg"` directly and ioremaps independently of normal probe lifecycle.
- Study notes: Baud generation is simple and explicit: `baud = uartclk / (quot + 2)` using `MA35_BAUD_MODE2`. RX path clears error flags by writing them back to `FSR`.

## `sources/bpf-next/drivers/tty/serial/max3100.c`
- Purpose: SPI-attached MAX3100 UART driver implemented as a serial core port plus workqueue/timer machinery to compensate for limited hardware interrupt capabilities.
- Important symbols: `struct max3100_port`, SPI transfer helper `max3100_sr()`, deferred engine `max3100_work()`, parity helpers `max3100_do_parity()` / `max3100_calc_parity()`, startup/shutdown, polling timer.
- Dependencies/configuration: SPI transport, serial core, module PM callbacks, DT compatible `"maxim,max3100"`, fixed major/minor range (`ttyMAX`). Uses a global `max3100s[]` array and registers the UART driver on first probe.
- Integration role: Each chip becomes one `uart_port`. IRQs or periodic timer kicks schedule a workqueue, and the workqueue performs synchronous SPI transactions to drain RX, push TX, update CTS, and commit deferred config/RTS/loopback changes.
- Risks: Probe ignores `uart_add_one_port()` failure and still returns success after logging. `max3100_shutdown()` skips teardown entirely when `suspending` is set, which relies on PM ordering. `tx_empty` / modem status are explicitly stale and refreshed asynchronously. RX/TX and config changes are serialized partly by `conf_lock`, partly by the single worker.
- Study notes: This file is a good example of adapting serial core to very constrained hardware: no true CTS interrupt, unusable TX-empty interrupt, manual parity handling, and polling-based modem status.

## `sources/bpf-next/drivers/tty/serial/max310x.c`
- Purpose: Shared driver for Maxim MAX3107/3108/3109/MAX14830 multiport UARTs over SPI or I2C, with regmap-backed register access, GPIO exposure, RS485 support, and per-port serial core integration.
- Important symbols: `struct max310x_port`, `struct max310x_one`, per-variant `max310x_devtype`, interface config `max310x_if_cfg`, detection `max310x_detect()`, clock setup `max310x_set_ref_clk()`, RX/TX handlers, threaded IRQ `max310x_ist()`.
- Dependencies/configuration: Uses regmap heavily; supports both SPI and I2C transports with distinct extended-register handling. Optional GPIO controller under `CONFIG_GPIOLIB`. DT match table selects device variant. Uses global `max310x_lines` bitmap for serial line allocation.
- Integration role: Transport probe builds one regmap per UART subport, `max310x_probe()` resets/checks hardware, configures reference clock/PLL, allocates line numbers, registers each `uart_port`, and requests one shared threaded IRQ for the device.
- Risks: RX handling has two paths; the batched fast path intentionally sacrifices per-character status precision except overrun. Line bitmap allocation is global across devices and variants. Driver initialization error paths are intricate because UART ports, clock enable, IRQ, and optional GPIO all have to unwind correctly.
- Study notes: Clock programming is a core part of this driver. `max310x_set_ref_clk()` searches PLL prediv/multiplier combinations to minimize baud error, then `max310x_set_baud()` uses integer+fractional BRG programming per port.

## `sources/bpf-next/drivers/tty/serial/mcf.c`
- Purpose: Freescale ColdFire on-chip UART driver with platform-data based port discovery, optional console support, and RS485 mode control.
- Important symbols: `struct mcf_uart`, `mcf_uart_ops`, RX/TX handlers `mcf_rx_chars()` / `mcf_tx_chars()`, interrupt handler `mcf_interrupt()`, RS485 callback `mcf_config_rs485()`, static `mcf_ports[10]`.
- Dependencies/configuration: Uses ColdFire-specific register/header definitions (`mcfuart.h`, `mcfsim.h`) and platform data `struct mcf_platform_uart`. Console support under `CONFIG_SERIAL_MCF_CONSOLE`.
- Integration role: Probe iterates platform-provided port descriptors, populates static `mcf_ports[]`, and registers each with serial core. TX/RX interrupts are enabled via a mirrored interrupt mask `pp->imr`; RS485 support toggles `TXRTS` behavior in mode registers.
- Risks: `mcf_config_port()` calls `request_irq()` directly rather than `startup()`, so IRQ lifetime differs from many drivers. `mcf_set_termios()` explicitly notes missing initialization of `read_status_mask`/`ignore_status_mask`; RX error filtering may therefore be incomplete. Modem control relies on board-specific macros that may be stubs.
- Study notes: Console and runtime device names intentionally share `ttyS`; this is an old-style embedded serial driver that assumes always-present internal UARTs and platform data instead of DT.

## `sources/bpf-next/drivers/tty/serial/men_z135_uart.c`
- Purpose: Driver for MEN 16z135 high-speed UART cores on the MCB bus, with large RX/TX FIFOs, modem-status handling, and configurable IRQ FIFO thresholds.
- Important symbols: `struct men_z135_port`, register helpers `men_z135_reg_set()` / `men_z135_reg_clr()`, IRQ handler `men_z135_intr()`, FIFO helpers `get_rx_fifo_content()`, `men_z135_handle_rx()`, `men_z135_handle_tx()`, module params `txlvl`, `rxlvl`, `align`, `rx_timeout`.
- Dependencies/configuration: Built on `mcb` subsystem instead of platform/PCI, serial core, MMIO FIFO RAM access, and module parameters controlling FIFO trigger levels and alignment policy.
- Integration role: Probe allocates a per-port page-sized RX bounce buffer, sets up `uart_port`, and lets serial core trigger `request_port()`/`startup()`. RX copies bulk FIFO contents from device RAM into the flip buffer and acknowledges the consumed byte count via `RX_CTRL`.
- Risks: Global `line` counter is decremented on remove, so hotplug/removal order could recycle indices awkwardly. `set_termios()` builds `lcr` by ORing fields without clearing previous bits first. `verify_port()` always rejects user-supplied reconfiguration. TX alignment mode is hardware-specific and could affect throughput/latency tradeoffs.
- Study notes: This file is worth reading for its split FIFO RAM model: RX/TX data use memory windows while control and status sit in separate registers, unlike conventional 16550-style FIFOs.

## `sources/bpf-next/drivers/tty/serial/meson_uart.c`
- Purpose: Amlogic Meson UART driver with DT-based probing, optional CTS/RTS support, dual tty driver naming (`ttyAML` vs `ttyS`), console support, earlycon, and poll hooks for kgdb/console polling.
- Important symbols: register bits `AML_UART_*`, global `meson_ports[]`, `meson_uart_ops`, `meson_uart_change_speed()`, `meson_receive_chars()`, probe helpers `meson_uart_probe_clocks()` / `meson_uart_probe()`.
- Dependencies/configuration: Platform/DT driver with several compatible strings and per-SoC quirks in `struct meson_uart_data` (`has_xtal_div2`, alternate uart driver choice). Console support under `CONFIG_SERIAL_MESON_CONSOLE`; poll hooks under `CONFIG_CONSOLE_POLL`.
- Integration role: Probe gets alias-based port ID, clocks, FIFO size, optional RTS/CTS flag, resets hardware before registration, then adds the port to the ընտry-specific `uart_driver`. Removal unregisters the shared driver when the last port disappears.
- Risks: Two separate `uart_driver` instances are selected by match data, so naming/driver lifetime depends on SoC. RX error accounting increments `frame` for parity errors in `meson_receive_chars()`. Removal scans `meson_ports[]` before unregistering the driver, which assumes one driver type remains globally coherent.
- Study notes: Baud programming has a notable split: if `uartclk == 24MHz`, it uses XTAL mode and optionally `/2`; otherwise it uses a `/4` reference path. `meson_uart_reset()` is intentionally called before `port->lock` exists.

## `sources/bpf-next/drivers/tty/serial/milbeaut_usio.c`
- Purpose: Socionext Milbeaut USIO UART driver with separate RX/TX IRQs, FIFO control, optional automatic flow control, console support, and earlycon.
- Important symbols: global `mlb_usio_ports[]`, per-port IRQ table `mlb_usio_irq[][]`, `mlb_usio_ops`, RX/TX handlers `mlb_usio_rx_chars()` / `mlb_usio_tx_chars()`, startup/shutdown, console helpers.
- Dependencies/configuration: Platform/DT driver for `"socionext,milbeaut-usio-uart"`, clock supplied via `devm_clk_get()`, port index taken from DT `"index"`, optional DT boolean `"auto-flow-control"`.
- Integration role: Probe maps MMIO, enables clock, stores separate RX/TX IRQ numbers, fills static `uart_port`, and registers it. Startup requests both IRQs, resets SCR/SSR/FCR/FBYTE state, and enables FIFO-backed RX/TX operation.
- Risks: `remove()` indexes `mlb_usio_ports` with `pdev->id`, while probe chooses line from DT `"index"`; mismatch is possible if platform IDs do not align. RX loop bounds and error handling are somewhat ad hoc (`max_count` starts at 2, then may be replaced by FIFO level). Driver uses a static port array with no explicit duplicate-index protection.
- Study notes: This hardware exposes separate TX and RX interrupts and a word-addressed register block; several register accesses mix `readb`/`writew`, so tracing width expectations matters when debugging.
