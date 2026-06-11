## `sources/bpf-next/drivers/tty/serial/timbuart.c`
- Purpose: platform UART driver for the Timberdale FPGA UART, wired into Linux `serial_core` as a single-port `uart_driver` exposing `ttyTU*`.
- Core state lives in `struct timbuart_port`: embedded `uart_port`, TX/RX servicing `tasklet`, cached interrupt-enable state `last_ier`, and a `usedma` switch that currently keeps the tasklet on the non-DMA path.
- Register interactions are MMIO against offsets/macros from `timbuart.h`; TX/RX flow is interrupt-driven but split into a top half (`timbuart_handleinterrupt`) that disables device IRQs and a tasklet (`timbuart_tasklet`) that drains/fills FIFOs and reprograms `TIMBUART_IER`.
- Important UART ops: `timbuart_startup` flushes RX, clears ISR, enables RX/CTS interrupts, then requests the shared IRQ; `timbuart_set_termios` maps requested baud to the nearest supported entry in `baudrates[]` via `get_bindex`; `timbuart_handle_{tx,rx}_port` maintain interrupt masks explicitly.
- Integration role: registered as a `platform_driver` named `"timb-uart"`; probe allocates one `timbuart_port`, binds resources/IRQ from the platform bus, registers the global `uart_driver`, and adds one port.
- Dependencies: Linux platform bus, `serial_core`, tasklets, tty flip buffer API, MMIO helpers, and resource management via `request_mem_region`/`ioremap`.
- Risks: `uart_register_driver()`/`uart_unregister_driver()` are done per-probe/per-remove even though `timbuart_driver` is global and `.nr = 1`; this design assumes one device instance and would not scale cleanly. TX accounting appears incomplete in `timbuart_tx_chars()` because bytes written are not visibly added to `port->icount.tx`.
- Study notes: CTS change handling is explicit (`CTS_DELTA` interrupt plus `uart_handle_cts_change`); RX is always re-enabled in the tasklet; `usedma` is present but unused in probe, so visible behavior is strictly programmed-I/O.

## `sources/bpf-next/drivers/tty/serial/timbuart.h`
- Purpose: local hardware definition header for the Timberdale UART driver.
- Important configuration: FIFO size is fixed at `2048`; register offsets define RX/TX FIFO, interrupt enable/pending/status, control, and baud selection registers.
- Key control bits: `TIMBUART_CTRL_RTS`, `TIMBUART_CTRL_CTS`, `TIMBUART_CTRL_FLSHTX`, `TIMBUART_CTRL_FLSHRX`.
- Key interrupt/status bits: `TXBF`, `TXBAE`, `CTS_DELTA`, `RXDP`, `RXBAF`, `RXBF`, `RXTT`, `RXBNAE`, `TXBE`; grouped masks `RXFLAGS` and `TXFLAGS` drive most ISR logic in `timbuart.c`.
- Integration role: provides the complete device ABI visible to the driver; no abstractions beyond macros.
- Device-numbering config is hard-coded with `TIMBUART_MAJOR 204` and `TIMBUART_MINOR 192`, matching the single-port `uart_driver` setup.
- Risk/study note: the header is narrowly scoped and hardware-specific; any register-layout mismatch would directly break ISR, flush, and baud programming logic because the `.c` file uses these constants everywhere without runtime probing.

## `sources/bpf-next/drivers/tty/serial/uartlite.c`
- Purpose: serial driver for Xilinx UARTLite controllers, supporting multiple instances (`CONFIG_SERIAL_UARTLITE_NR_UARTS`), OF binding, console, earlycon, polling, and runtime PM.
- Core private state is `struct uartlite_data`: runtime-selected MMIO endianness ops (`uartlite_reg_ops`), optional clock handle, synthesized baud, and fixed line-format flags from DT.
- Important symbols/configuration: `ULITE_STATUS_*`/`ULITE_CONTROL_*` define a tiny 4-register device model; `ulite_ports[]` is the global port table; `ULITE_MAJOR/MINOR` become dynamic when configured for more than four UARTs.
- RX/TX path is simple PIO: `ulite_isr()` loops until neither `ulite_receive()` nor `ulite_transmit()` makes progress, then pushes the tty flip buffer once if any work occurred.
- Device-tree integration in `ulite_probe()` reads `port-number`, `current-speed`, `xlnx,use-parity`, `xlnx,odd-parity`, and `xlnx,data-bits`; unsupported framing choices are masked out later in `ulite_set_termios()` so the tty view matches synthesized hardware.
- Resource/PM integration: optional `s_axi_aclk`, autosuspend runtime PM, `ulite_pm()` serial-core callback, and suspend/resume wrappers that delegate to `uart_suspend_port()`/`uart_resume_port()`.
- Console path is extensive: standard console write/setup, early console declarations for multiple compatible strings, and optional poll-mode hooks.
- Risks: `clk_enable()`/`clk_disable()` are called even when `pdata->clk` may be `NULL` after optional lookup failure, so correctness depends on clock API NULL tolerance. Endianness probing writes to control/status during `ulite_request_port()`, so probing itself has side effects on live hardware.
- Study notes: unlike many drivers here, the global `uart_driver` is registered once in module init and ports are assigned dynamically with `ulite_assign()`.

## `sources/bpf-next/drivers/tty/serial/ucc_uart.c`
- Purpose: Freescale QUICC Engine UART driver, including optional “Soft-UART” microcode support for QE parts that need firmware-backed UART mode.
- Core state is `struct uart_qe_port`, which combines `uart_port` with QE/UCC hardware descriptors, parameter RAM view (`ucc_uart_pram`), DMA-coherent buffer pools, RX/TX buffer descriptor rings, and `ucc_slow` library state.
- Important configuration: hard cap of four ports (`UCC_MAX_UART`), four RX and four TX BDs per port, 32-byte per-BD buffers, and close-drain timeout `UCC_WAIT_CLOSING`. Soft-UART globals `soft_uart` and `firmware_loaded` affect probe/startup behavior across all instances.
- TX/RX integration is BD-ring based: `qe_uart_tx_pump()` copies tty FIFO data into available TX BDs; `qe_uart_int_rx()` walks completed RX BDs, translating BD status bits into tty flags; `qe_uart_int()` acks QE events and dispatches RX/TX/break handling.
- Hardware initialization is split: `qe_uart_request_port()` allocates UCC slow-port resources plus coherent DMA buffers; `qe_uart_initbd()` lays out RX/TX descriptor rings; `qe_uart_init_ucc()` programs parameter RAM, GUMR registers, and issues QE init commands.
- Device-tree integration is central in `ucc_uart_probe()`: reads `reg`, `cell-index` or `device-id`, `rx-clock-name`, `tx-clock-name`, `port-number`, IRQ, QE `brg-frequency`/`bus-frequency`, and optionally `soft-uart`. Probe also ties into the QE library for clock-source mapping and BRG setup.
- Firmware path on PPC32: `soft_uart_init()` detects `soft-uart`, checks existing QE firmware, otherwise requests a SoC/revision-specific blob asynchronously via `request_firmware_nowait()`. `qe_uart_startup()` rejects Soft-UART startup until `firmware_loaded` is true.
- Risks: `firmware_loaded` and `soft_uart` are global, not per-port, so mixed hardware/mode scenarios are coupled. `qe_uart_request_port()` allocates DMA buffers after `ucc_slow_init()` but visible failure paths do not free `ucc_slow` state there. Probe stores a QE node reference in `qe_port->np` and separately overwrites local `np`, so ownership tracking is subtle.
- Study notes: this driver depends heavily on the Freescale QE support stack (`ucc_slow_*`, `qe_issue_cmd`, `qe_setbrg`, firmware helpers) and is closer to a DMA/network-style ring driver than a simple FIFO UART.

## `sources/bpf-next/drivers/tty/serial/vt8500_serial.c`
- Purpose: VT8500/WM8505-family UART driver for WonderMedia/VIA SoCs, with OF probing and optional console/poll support.
- Core private state is `struct vt8500_port`: embedded `uart_port`, clock handle, cached interrupt-enable bits `ier`, clock predivisor, and a capability flag field currently used for `VT8500_HAS_SWRTSCTS_SWITCH`.
- Important register model: status/enable bits are separated across `URISR`/`URIER`; FIFOs are memory windows at `0x1000`/`0x1020`; line-control bits cover TX/RX enable, framing, RTS, loopback, DMA, break, and software RTS/CTS.
- RX/TX path is straightforward PIO: `vt8500_irq()` acks all active status bits, then dispatches `handle_rx()`, `handle_tx()`, and CTS delta wakeups under the port lock; `handle_tx()` uses `uart_port_tx()` to emit bytes while FIFO space exists.
- Termios programming: `vt8500_set_termios()` computes baud via `vt8500_set_baud_rate()`, programs parity/width/stop bits into `URLCR`, optionally enables software RTS/CTS switching, resets FIFOs, and reconstructs the interrupt mask.
- Probe integration: OF match data selects capability flags, port index comes from serial alias or a bitmap allocator, MMIO is `devm_platform_get_and_ioremap_resource()`, clock comes from `of_clk_get()`, and effective `uartclk` is derived from the hardware oversampling/predivider formula rather than raw clock rate.
- Console and poll support are local and minimal; the driver is built in with `device_initcall` and registers a six-port `uart_driver` named `ttyWMT`.
- Risks: probe does not check the return value of `uart_add_one_port()`. Several failure paths after reserving a bitmap slot or enabling the clock do not visibly clear the bit or disable/unprepare the clock. `vt8500_break_ctl()` only handles assertion, not explicit break deassertion. `vt8500_console_write()` appears to call `vt8500_write()` with swapped value/offset arguments when disabling/restoring interrupts.
- Study notes: `read_status_mask` is used inversely in `handle_rx()` (`c &= ~port->read_status_mask`), so error-bit filtering deserves close reading if behavior is being modified.

## `sources/bpf-next/drivers/tty/serial/xilinx_uartps.c`
- Purpose: Cadence/Xilinx PS UART driver for Zynq/ZynqMP-class hardware, with runtime PM, suspend/resume, console/earlycon, RS485, clock-rate change handling, optional GPIO-backed RTS, and modem-control support.
- Core private state is `struct cdns_uart`: pointers to the shared `uart_port`, functional and APB clocks, current baud, clock notifier, RXBS quirk flags, optional CTS override, optional RTS GPIO, RS485 timer state, and reset controller.
- Important configuration knobs: module params `rx_trigger_level` and `rx_timeout`; hardware supports up to 16 ports and 64-byte FIFOs. Quirk `CDNS_UART_RXBS_SUPPORT` enables per-byte RX status via `CDNS_UART_RXBS`, used for newer compatibles.
- RX path `cdns_uart_handle_rx()` drains FIFO until `SR_RXEMPTY`, translating framing/parity/overrun/break from either ISR bits or `RXBS`; TX path `cdns_uart_handle_tx()` fills FIFO and uses TX-empty interrupts to continue draining tty data. Interrupt handler acks ISR first, services TX, then RX unless RX is disabled.
- Baud programming is explicit and nontrivial: `cdns_uart_calc_baud_divs()` searches `BDIV`/`CD` pairs, optionally dividing the input clock by 8, and accepts the requested baud only if error is below 3%; `cdns_uart_set_termios()` resets TX/RX around divider changes.
- Integration role: platform driver probe allocates both `cdns_uart` and `uart_port`, fetches clocks and optional reset, registers the global `uart_driver` lazily on first instance, enables runtime PM/autosuspend, parses DT quirks, RS485 mode, and optional RTS GPIO, then adds the port.
- Power-management depth is high: serial-core PM callback, runtime suspend/resume, system suspend/resume, wakeup-aware console handling, and a clock-rate notifier that temporarily disables TX/RX around parent clock changes.
- Console support covers earlycon for multiple compatible strings and a full runtime console path keyed off a global `console_port`.
- Risks: the global `instances`/lazy `uart_register_driver()` pattern makes probe/remove ordering important. RS485 relies on hrtimer sequencing plus TX-empty interrupts, so race-sensitive changes around `start_tx`/`stop_tx` need care. `cts-override` bypasses hardware modem status entirely, which may surprise generic tty users.
- Study notes: this is the richest driver in the set for feature surface; most behavior pivots on `serial_core` callbacks plus explicit register-level reset/enable sequences.

## `sources/bpf-next/drivers/tty/serial/zs.c`
- Purpose: DECstation Zilog Z85C30 SCC serial driver for IOASIC-based systems, exposing up to four `ttyS*` ports across two SCC chips and handling unusual modem-line wiring between channel A and B.
- Core structures come from `zs.h`: `struct zs_port` stores cached SCC write registers, modem state, break state, and `clk_mode`; `struct zs_scc` groups two channels with a shared lock and IRQ reference count.
- Hardware access is register-indirect and timing-sensitive: `read_zsreg()`/`write_zsreg()` select indexed SCC registers via the control port, use `fast_iob()`, and enforce `udelay(2)` recovery gaps. `load_zsregs()` writes the cached programming sequence in hardware-safe order after draining output.
- RX/TX/IRQ flow: `zs_interrupt()` reads RR3 from channel A and prioritizes RX before status before TX for both channels; `zs_receive_chars()` interprets SCC error bits plus software-added break/sysrq flags; `zs_raw_transmit_chars()` sends one char at a time because FIFO depth is effectively 1.
- Modem-control handling is hardware-specific: for channel B, CTS/DCD come from B-side RR0, but RI/DSR are inferred from channel A signals because of board wiring. Helpers `zs_raw_get_ab_mctrl()` and `zs_raw_xor_mctrl()` centralize this mapping.
- Startup/shutdown share the chip IRQ via `atomic_t irq_guard`; the first opened channel requests the shared IRQ, the last closed channel frees it. `zs_reset()` performs SCC hardware reset once per chip, then reloads channel register images.
- Termios programming mutates cached write-register images (`regs[]`) for character size, parity, stop bits, BRG values, break/CTS/DCD interrupt enables, and RX enable, then pushes them with `load_zsregs()`.
- Integration role: no platform bus here; `zs_probe_sccs()` discovers up to two SCCs from DECstation interrupt/resource globals, initializes per-port metadata, then module init registers a fixed `uart_driver` and adds all discovered ports.
- Risks: much behavior depends on cached register state staying authoritative; direct hardware changes elsewhere would desynchronize the driver. Several helpers busy-wait with fixed loop counts (`*_drain`), so hung hardware degrades into polling timeouts rather than robust recovery. The modem-line remapping makes channel-B behavior non-obvious and easy to break.
- Study notes: console support is designed to coexist with PROM console use, so `zs_pm()` and console write paths intentionally manipulate TX enable/interrupts conservatively.

## `sources/bpf-next/drivers/tty/serial/zs.h`
- Purpose: shared internal/header definitions for the DECstation Z85C30 driver.
- Important types: `struct zs_port` embeds `uart_port` plus cached SCC register image, modem state, break bookkeeping, and selected clock mode; `struct zs_scc` groups two ports with a lock, IRQ guard, and one-time initialization state.
- Important configuration helpers: `ZS_BRG_TO_BPS()` and `ZS_BPS_TO_BRG()` convert between baud-rate generator constants and bit rates using the SCC clock formula.
- Register ABI coverage is comprehensive: write-register indices `R0`..`R15`, read/write bit definitions for interrupt control, RX/TX enable, framing/parity/stop-bit modes, modem control, BRG source, loopback, break, and interrupt-pending flags.
- Integration role: this header is the hardware contract for `zs.c`; the implementation stores desired register programming in `zs_port.regs[]` using these bit macros and replays them into the SCC.
- Study notes: the header also documents the asymmetry between write and read register meanings, which is essential because the driver frequently translates termios/modem state into cached write-register bits and IRQ handlers decode separate read-register status bits.
- Risk: many symbols are low-level SCC protocol bits with overloaded meanings across sync/async modes; changes need discipline because the driver assumes these constants exactly match the Z85C30 programming model.
