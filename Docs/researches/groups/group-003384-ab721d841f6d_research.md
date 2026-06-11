## `sources/bpf-next/drivers/tty/serial/mpc52xx_uart.c`
Purpose: Linux `uart_port` driver for Freescale MPC52xx/MPC512x PSC blocks used in UART mode, including console support and OF-based enumeration/probing.

Important symbols/configuration:
- `struct psc_ops` is the central hardware-abstraction layer; chip families plug different FIFO, IRQ, clock, and baudrate logic through `mpc52xx_psc_ops`, `mpc5200b_psc_ops`, `mpc512x_psc_ops`, and `mpc5125_psc_ops`.
- Global `psc_ops` is selected from OF match data during enumeration and then used everywhere in runtime paths.
- `mpc52xx_uart_ports[]` stores all serial-core ports; `mpc52xx_uart_nodes[]` maps DT nodes to tty indices.
- `mpc52xx_uart_ops` wires serial core callbacks; `mpc5xxx_uart_process_int()` is the shared interrupt work loop.
- `CONFIG_PPC_MPC52xx` and `CONFIG_PPC_MPC512x` gate materially different implementations: classic PSC status/IMR handling vs FIFO-controller-driven MPC512x paths.
- `CONFIG_SERIAL_MPC52xx_CONSOLE` adds console init/setup/write and early OF enumeration.

Dependencies:
- Serial core (`uart_*`, `uart_port_tx`, `uart_add_one_port`, console helpers).
- OF/platform APIs, clock framework, PPC-specific PSC register definitions from `<asm/mpc52xx*.h>`.
- MPC512x depends on separate FIFO controller mapping, shared IRQ, and extra clocks (`mclk`, `ipg`).

Integration role:
- Binds DT compatibles such as `fsl,mpc5200-psc-uart`, `fsl,mpc5121-psc-uart`, `fsl,mpc5125-psc-uart`.
- Registers a `uart_driver` exposing `ttyPSC*`, and optionally a console.
- On MPC512x, driver init also initializes the global PSC FIFO controller before platform probing.

Risks:
- `psc_ops` is global rather than per-port, so mixed compatible variants in one system would be fragile; the code implicitly assumes one effective hardware family/model behavior at a time.
- Comments acknowledge possible races if PSC status bits lag FIFO accesses; RX/TX ready logic depends heavily on those bits.
- `read_status_mask` is reused as a shadow interrupt-mask field on some paths and as temporary interrupt-save storage on others; that is subtle and easy to break.
- FIFO/clock init and shared IRQ handling on MPC512x are global-state heavy (`psc_fifoc`, `psc_fifoc_irq`, clock arrays).

Study notes:
- Read `psc_ops` first, then compare `mpc52xx_psc_*`, `mpc512x_psc_*`, and `mpc5125_psc_*` to understand which register semantics differ.
- The main receive/transmit behavior is concentrated in `mpc52xx_uart_int_rx_chars()`, `mpc52xx_uart_int_tx_chars()`, and `mpc5xxx_uart_process_int()`.
- Device-tree enumeration (`mpc52xx_uart_of_enumerate`) happens before probe and even before console registration, so tty numbering is DT-order driven.

## `sources/bpf-next/drivers/tty/serial/mps2-uart.c`
Purpose: Minimal ARM MPS2 UART driver with optional combined-IRQ mode, console support, and earlycon registration.

Important symbols/configuration:
- Register map is simple: `DATA`, `STATE`, `CTRL`, `INT`, `BAUDDIV`.
- `struct mps2_uart_port` extends `uart_port` with clock handle plus separate RX/TX IRQs and `UART_PORT_COMBINED_IRQ`.
- TX uses `mps2_uart_tx_chars()` and a “slow-start” in `mps2_uart_start_tx()` to seed transmission before IRQ-driven refill.
- RX path is polling the `UARTn_STATE_RX_FULL` bit and pushing bytes to tty.
- `ports_idr` is used to assign/find tty line numbers and console instances; aliases are preferred, cyclic allocation is fallback.
- `CONFIG_SERIAL_MPS2_UART_CONSOLE` adds console and OF earlycon support.

Dependencies:
- Serial core, platform/OF APIs, common clock framework, IDR allocator.
- Device tree must provide one IRQ (combined) or three IRQs (rx, tx, overrun).

Integration role:
- Registers `ttyMPS*` ports via `uart_add_one_port()`.
- OF match is only `"arm,mps2-uart"`.
- `arch_initcall()` registers the driver early enough for platform serial usage.

Risks:
- No modem-control implementation beyond fixed always-asserted return values.
- `set_termios()` forces fixed framing (`8N1`, no flow control), so hardware capability exposure is intentionally narrow.
- TX empty is inferred from “not full”, which is enough for flow but not a true drain check.
- No visible remove path or clock disable on remove; lifecycle is probe/register-centric.

Study notes:
- This file is structurally straightforward: startup IRQ registration, RX/TX handlers, and a very small termios model.
- Combined-IRQ handling is implemented by dispatching RX, then TX, then overrun handlers in sequence.
- Early console path reuses `uart_console_write()` with direct register polling and no extra hardware setup.

## `sources/bpf-next/drivers/tty/serial/msm_serial.c`
Purpose: Qualcomm MSM/MSM-UARTDM serial driver supporting classic FIFO mode, UARTDM packed FIFO mode, DMA for RX/TX, console/earlycon, power management, and OPP-based clock-rate selection.

Important symbols/configuration:
- `struct msm_port` wraps `uart_port` with clocks, interrupt mask shadow `imr`, UARTDM version flag, break tracking, and two `struct msm_dma` channels.
- Large register/bitfield block covers both non-DM and UARTDM variants; version enum `UARTDM_1P1..1P4` changes DMA enable bits and transfer rules.
- DMA is first-class: `msm_request_tx_dma()`, `msm_request_rx_dma()`, `msm_handle_tx_dma()`, `msm_start_rx_dma()`, and completion callbacks.
- Baud setup is split between clock-rate choice (`msm_find_best_baud()`, OPP/clk rounding) and hardware divisor encoding (`MSM_UART_CSR`, stale watermark programming).
- RX has three modes: single-char FIFO, UARTDM packed FIFO (`msm_handle_rx_dm()`), and DMA completion path (`msm_complete_rx_dma()`).
- Console/earlycon support covers both `qcom,msm-uart` and `qcom,msm-uartdm`.

Dependencies:
- Serial core, tty flip layer, clk + OPP frameworks, DMAengine plus Qualcomm ADM peripheral config, platform/OF APIs.
- DT compatible data distinguishes UARTDM versions via `msm_uartdm_table`.

Integration role:
- Exposes `ttyMSM*`.
- Probe selects static slot from `msm_uart_ports[]` by DT alias or fallback atomic allocator, sets clocks, OPP table, MMIO base, IRQ, then calls `uart_add_one_port()`.
- PM hooks suspend/resume ports through serial core.

Risks:
- RX/TX paths are highly stateful; DMA, stale-event handling, and interrupt masks interact tightly and are easy to regress.
- `msm_shutdown()` disables only `clk`, not `pclk`, unlike startup/init paths that enable both; power symmetry is non-obvious.
- Some code mixes direct hardware resets with DMA stop/flush sequencing; ordering comments indicate hardware stall hazards.
- Static `slop`/`count` in polling mode are global to the function, not per-port, so concurrent poll use would be questionable.

Study notes:
- Read by mode: startup/baud config, TX selection (PIO vs DMA), RX selection (FIFO/DM/DMA), then IRQ handler.
- The most important design split is classic UART vs UARTDM; many helpers branch on `is_uartdm`.
- `msm_set_baud_rate()` is a key integration point: it reprograms clock/CSR/watermarks, resets hardware, restores interrupts, and re-enables RX/TX.

## `sources/bpf-next/drivers/tty/serial/mux.c`
Purpose: PA-RISC serial MUX driver for HP server console hardware, implemented as a polling UART driver with optional console support.

Important symbols/configuration:
- `struct mux_port` is tiny: `uart_port` plus `enabled`.
- MMIO layout is fixed by `MUX_OFFSET`, `MUX_LINE_OFFSET`, `IO_DATA_REG_OFFSET`, and `IO_DCOUNT_REG_OFFSET`.
- Hardware protocol is unusual: reads from the data register can return status markers (`MUX_STATUS`, `MUX_EOFIFO`, `MUX_BREAK`) rather than raw bytes.
- There is no hardware interrupt path; `mux_poll()` timer periodically invokes `mux_read()` and `mux_write()` on enabled ports.
- `get_mux_port_count()` inspects PA-RISC IODC data and overrides K-class built-in hardware to one connected port.

Dependencies:
- Serial core, tty flip layer, PA-RISC platform APIs (`parisc_device`, `pdc_iodc_read`, driver tables).
- Console support under `CONFIG_SERIAL_MUX_CONSOLE`.

Integration role:
- Registers `ttyB*` with `uart_register_driver()` on first detected device.
- Probes both built-in and generic parisc MUX devices, intentionally ordering built-in detection first.
- Starts a global timer only if at least one port was detected.

Risks:
- Polling-only design means latency and throughput are bounded by `MUX_POLL_DELAY`; no interrupt-driven backpressure.
- Many uart_ops are stubs (`set_termios`, stop/start tx/rx, break control, resource request/release), reflecting console-first support only.
- Global `port_cnt`/`mux_ports[]` bookkeeping is simple but removal compacts nothing; ordering assumptions matter when multiple devices exist.
- `mux_console_write()` writes directly through port 0 without serial-core locking.

Study notes:
- This is intentionally limited hardware support; treat it as a polled console/TTY bridge rather than a feature-complete UART.
- Data framing is hardware-specific and encoded in the high nibble of reads; `mux_read()` is the core logic worth understanding.
- Probe/remove are tied to parisc device identity tables rather than OF/platform matching.

## `sources/bpf-next/drivers/tty/serial/mvebu-uart.c`
Purpose: Marvell Armada 3700 UART driver plus a companion clock-provider driver that manages the shared UART parent-clock/divider fabric.

Important symbols/configuration:
- Two UART register layouts are supported through `struct mvebu_uart_driver_data`: standard and extended variants (`uart_std_driver_data`, `uart_ext_driver_data`).
- Per-port runtime object `struct mvebu_uart` stores `uart_port`, optional clock, one or two IRQs, and PM register snapshots.
- `mvebu_uart_baud_rate_set()` programs `UART_BRDV` and `UART_OSAMP`, with careful handling of default x16 vs fractional divisors.
- TX/RX interrupt enable/status bits vary by variant and are abstracted via `UART_*` access macros and per-variant flags.
- Console support includes earlycon and regular console; regular console explicitly disables/restores interrupt sources around writes.
- Separate clock-provider code (`mvebu_uart_clock_*`) exports `uart_1`/`uart_2` clocks and reprograms the shared UART1 clock-control register while preserving live baud rates on both ports.

Dependencies:
- Serial core, tty layer, OF/platform/clk frameworks, `readl_poll_timeout_atomic` for console waits.
- DT compatibles: UARTs use `"marvell,armada-3700-uart"` / `-uart-ext`; clock provider uses `"marvell,armada-3700-uart-clock"`.

Integration role:
- Registers `ttyMV*` UARTs and also a platform clock provider in the same translation unit.
- Probe handles both legacy single-IRQ bindings and newer named RX/TX IRQ bindings.
- Clock provider selects a usable parent clock/divisor combination and exposes child clocks to the UART devices.

Risks:
- Shared `UART_BRDV` ownership between UART1 baud divisor and common clock-selection bits is subtle; the global spinlock is critical.
- The clock-provider `prepare()` path mutates live divisors to preserve baud rate across parent-clock switching; cross-port correctness depends on both register snapshots and the assumption of one-time configuration.
- Termios support is intentionally narrow: only baud, `CREAD`, `INPCK`, `IGNPAR` are meaningfully applied; other framing options are preserved from `old`.
- Extended UART requires explicit clearing of break/error bits after RX reads to avoid interrupt loops.

Study notes:
- This file is really two drivers: UART and UART-clock. They are coupled by shared register semantics and `mvebu_uart_lock`.
- For the UART side, startup/shutdown and `mvebu_uart_rx_chars()` are the main behavior centers.
- For the clock side, `mvebu_uart_clock_prepare()` is the key routine; it explains the hardware-sharing problem and its workaround.

## `sources/bpf-next/drivers/tty/serial/mxs-auart.c`
Purpose: Freescale MXS / STMP / Alphascale ASM9260 application-UART driver with optional DMA, modem-control GPIO integration, and console support.

Important symbols/configuration:
- `struct mxs_auart_port` combines `uart_port`, per-SoC register layout/vendor data, clocks, DMA channels/buffers, GPIO-backed modem control, and flag bits like `MXS_AUART_DMA_ENABLED`, `MXS_AUART_RTSCTS`.
- Register access is abstracted through vendor offset tables (`mxs_stmp37xx_offsets`, `mxs_asm9260_offsets`) and helpers `mxs_read/write/set/clr`.
- DMA is optional and only enabled for certain flow-control cases; TX uses `mxs_auart_dma_tx()`, RX is re-armed through `mxs_auart_dma_prep_rx()` and `dma_rx_callback()`.
- Termios programming in `mxs_auart_settermios()` handles parity, word length, stop bits, CREAD, RTS/CTS, baud divisor encoding, and DMA RX transition.
- Modem signals can come from GPIOs via `serial_mctrl_gpio`; IRQs are requested per GPIO and fed back into serial-core modem-status handlers.
- `ASM9260_AUART` has materially different register offsets/bit names and clocking rules, plus extra clock setup (`mod` and `ahb`).

Dependencies:
- Serial core, tty layer, DMAengine, clk framework, platform/OF APIs, GPIO consumer API, `serial_mctrl_gpio`.
- DT match data picks one of `IMX23_AUART`, `IMX28_AUART`, or `ASM9260_AUART`.

Integration role:
- Registers `ttyAPP*`.
- Probe maps MMIO, gets line number from DT alias, requests the main UART IRQ plus optional GPIO IRQs, initializes vendor register layout, then adds the port.
- Console path uses the same port objects and temporarily ungates/enables the block around writes.

Risks:
- DMA enablement is conditional and constrained by hardware errata/comments; mixing DMA with GPIO-backed RTS/CTS is explicitly warned against and forcibly disabled.
- Probe/remove indexing looks inconsistent: probe stores `auart_port[s->port.line]`, but failure/remove paths reference `pdev->id`; if `pdev->id` differs from alias-derived line, cleanup could target the wrong slot.
- RX DMA callback trusts `AUART_STAT_RXCOUNT_MASK` after DMA completion and pushes raw buffer data without per-byte error inspection.
- Clock lifecycle differs for ASM9260 vs non-ASM parts; non-ASM clocks are obtained but not explicitly enabled in probe, only in startup/console paths.

Study notes:
- Start with the vendor abstraction and devtype checks; that explains why ASM9260 support is interleaved rather than split out.
- The main operational split is PIO vs DMA; `mxs_auart_tx_chars()` and RX setup in `mxs_auart_settermios()` show when the driver switches modes.
- GPIO-backed modem-control support is substantial here and is part of the active interrupt model, not just optional polling.
