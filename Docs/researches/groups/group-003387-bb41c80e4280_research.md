## `sources/bpf-next/drivers/tty/serial/sc16is7xx.c`
- Purpose: common serial-core driver for NXP SC16IS74x/75x/76x UART expanders, independent of SPI vs I2C transport. It implements `uart_ops`, chip reset/probe/remove, IRQ/poll handling, GPIO exposure, RS485, and regmap policy.
- Important symbols/configuration: large register/bitfield map for the device; `struct sc16is7xx_one` is per-UART state, `struct sc16is7xx_port` is per-chip state; `sc16is7xx_uart` registers `ttySC*`; exported `sc16is74x_devtype`...`sc16is762_devtype`; exported `sc16is7xx_regcfg`, `sc16is7xx_probe/remove`, DT match table, and regmap port helpers.
- Key mechanics: transport access is abstracted through regmap helpers; `sc16is7xx_regs_lock/unlock()` serialize access to special/enhanced register banks by changing `LCR` and bypassing regcache; TX, modem-line polling, and deferred register updates run on a dedicated `kthread_worker`; IRQ mode falls back to polling if no IRQ is available.
- Dependencies: Linux serial core (`uart_port`, `uart_ops`, tty flip helpers), regmap, kthread work, clk, device properties, optional gpiolib, RS485 support from serial core.
- Integration role: this is the reusable core used by the transport frontends. Frontends supply per-port regmaps and an IRQ number, then this file owns UART registration, runtime behavior, and chip-specific policy.
- Risks: many raw `regmap_*` calls ignore return codes, so bus faults mostly surface indirectly; shared-address-bank access is fragile and relies on consistent locking discipline; modem status is partly polled (`ms_work`) even with interrupts, which can hide timing assumptions; IRQ handler always returns `IRQ_HANDLED`, so shared-line noise relies on threaded filtering rather than top-half rejection.
- Study notes: trace `sc16is7xx_probe()` → `sc16is7xx_setup_channel()` → `uart_add_one_port()` for bring-up, then `sc16is7xx_startup()`, `sc16is7xx_port_irq()`, `sc16is7xx_handle_rx()/handle_tx()` for runtime behavior. The register-bank comments explain most of the driver’s locking design.

## `sources/bpf-next/drivers/tty/serial/sc16is7xx.h`
- Purpose: shared public header for the SC16IS7xx common core and transport drivers.
- Important symbols/configuration: `SC16IS7XX_MAX_PORTS`, `struct sc16is7xx_devtype`, exported devtype instances, exported `sc16is7xx_regcfg`, DT match table, regmap naming/mask helpers, and common `probe/remove` entry points.
- Dependencies: only basic kernel types plus regmap and OF device-table declarations.
- Integration role: frontends include this to discover variant metadata and to construct transport-specific regmaps before calling the common core.
- Risks: the interface is intentionally narrow; most chip-specific behavior lives in the `.c` file, so consumers must not assume more than port count/GPIO count and regmap helper semantics.
- Study notes: this header defines the ABI between `sc16is7xx.c` and the SPI/I2C wrapper drivers.

## `sources/bpf-next/drivers/tty/serial/sc16is7xx_i2c.c`
- Purpose: I2C transport wrapper for the SC16IS7xx core.
- Important symbols/configuration: `sc16is7xx_i2c_probe()` clones `sc16is7xx_regcfg`, sets per-port `name`, `read_flag_mask`, and `write_flag_mask`, creates one regmap per UART channel with `devm_regmap_init_i2c()`, then calls `sc16is7xx_probe()`.
- Dependencies: I2C core, regmap-I2C backend, device match data, the common SC16IS7xx namespace imports.
- Integration role: this file contributes only bus wiring and device ID tables; all UART behavior is delegated to `sc16is7xx.c`.
- Risks: regmap creation errors are deferred to common probe by storing `ERR_PTR`s in the array; no extra bus-specific recovery exists here.
- Study notes: compare with the SPI variant to see how channel selection is encoded differently per bus.

## `sources/bpf-next/drivers/tty/serial/sc16is7xx_spi.c`
- Purpose: SPI transport wrapper for the SC16IS7xx core.
- Important symbols/configuration: enforces 8-bit words and SPI mode 0, defaults `max_speed_hz` to `4 * HZ_PER_MHZ`, defines `SC16IS7XX_SPI_READ_BIT`, and builds one regmap per UART channel via `devm_regmap_init_spi()`. Read masks must include both port-select bits and the SPI read bit.
- Dependencies: SPI core, regmap-SPI backend, device match data, common SC16IS7xx exports.
- Integration role: bus-specific frontend analogous to the I2C file; it translates SPI framing quirks into regmap config and hands off to the common core.
- Risks: unsupported SPI modes fail probe early; default speed is hardcoded if firmware leaves it unset; like I2C, regmap init failures are only surfaced by the common probe path.
- Study notes: the comment about `read_flag_mask` is the main SPI-specific subtlety; everything else is transport boilerplate.

## `sources/bpf-next/drivers/tty/serial/sccnxp.c`
- Purpose: standalone serial driver for older NXP/Philips SCC/SCN UART families on a platform bus, with optional console and optional polling mode.
- Important symbols/configuration: `struct sccnxp_chip` captures per-variant limits and quirks; `baud_std[]` is the discrete baud-rate table; `struct sccnxp_port` owns the `uart_driver`, per-line `uart_port`s, IMR shadow, timer/poll state, and platform data. Register access is direct MMIO via `readb/writeb` with required inter-cycle `ndelay()`.
- Key mechanics: `sccnxp_set_baud()` either programs timer-based divisors or chooses the closest table entry; RX/TX are interrupt-driven through ISR bits multiplexed per channel; platform data controls modem GPIO mapping and polling interval.
- Dependencies: serial core, platform bus/resource helpers, optional console support, clock and regulator frameworks, `serial-sccnxp` platform data.
- Integration role: unlike SC16IS7xx, this file is self-contained: it registers its own `uart_driver`, adds all ports, and handles chip/board integration directly.
- Risks: driver-private `uart_driver` registration per device instance is unusual and couples lifecycle tightly to probe/remove; `uart_add_one_port()` return values in the loop are ignored; polling mode uses a timer instead of threaded work, so RX/TX latency is board-data dependent; modem-control behavior depends heavily on external `pdata.mctrl_cfg`.
- Study notes: follow `sccnxp_probe()` for setup, then `sccnxp_handle_events()` for runtime dispatch. The baud logic is worth studying because it mixes table-based and timer-derived programming.

## `sources/bpf-next/drivers/tty/serial/serial-tegra.c`
- Purpose: NVIDIA Tegra high-speed UART driver with mixed PIO/DMA TX/RX paths, per-SoC quirks, runtime baud-clock programming, and platform/DT integration.
- Important symbols/configuration: `struct tegra_uart_chip_data` describes SoC quirks; `struct tegra_uart_port` holds port state, register shadows, DMA channels/buffers, flow-control state, baud-tolerance tables, and PIO/DMA mode flags. `tegra*_uart_chip_data` tables select behavior from DT compatible strings.
- Key mechanics: `tegra_uart_hw_init()` resets the block, configures FIFO thresholds, programs a default baud so RX DMA can start, then enables interrupts; TX dynamically chooses PIO or DMA based on size/alignment; RX DMA is terminated and drained on timeout/EORD interrupts; baud-rate programming may adjust the parent clock and validate error tolerance.
- Dependencies: serial core, 8250 register definitions, DMA engine, clk/reset frameworks, OF, platform bus, tty flip helpers.
- Integration role: full UART implementation for Tegra SoCs, registered as `ttyTHS*`, with the serial core providing TTY plumbing and this file handling hardware-specific details.
- Risks: DMA and PIO paths interleave in the IRQ handler and rely on shadow-register coherence; RX handling temporarily toggles RTS around DMA termination, which is sensitive to flow-control expectations; some cleanup paths partially duplicate clock disable/free logic; `request_irq()` is used directly in startup rather than devm-managed IRQ tied to probe.
- Study notes: the main control flow is `probe` → `uart_add_one_port` → `startup` → `tegra_uart_hw_init`; for runtime, focus on `tegra_uart_isr()`, `tegra_uart_start_next_tx()`, and RX DMA completion/termination helpers.

## `sources/bpf-next/drivers/tty/serial/serial_base.h`
- Purpose: internal header for the newer serial-core “base bus” layer that models controller and port devices separately from physical UART drivers.
- Important symbols/configuration: `struct serial_ctrl_device` and `struct serial_port_device`; helper casts; declarations for base-bus init/exit, device add/remove, and the registration path split between `serial_ctrl_*`, `serial_core_*`, and base-driver registration.
- Dependencies: core device model, IDA, `uart_port`, `uart_driver`.
- Integration role: shared contract between `serial_base_bus.c`, `serial_ctrl.c`, `serial_port.c`, and `serial_core.c`.
- Risks: it is an internal API, not a stable external header; the distinction between “ctrl”, “port”, and serial core helpers matters for lifecycle and PM.
- Study notes: read alongside `serial_base_bus.c` and `serial_port.c` to see how `uart_add_one_port()` now creates extra device objects.

## `sources/bpf-next/drivers/tty/serial/serial_base_bus.c`
- Purpose: implements the `serial-base` bus and the synthetic controller/port device objects used by serial core.
- Important symbols/configuration: `serial_ctrl_type`, `serial_port_type`, `serial_base_bus_type`, `serial_base_device_init()`, and add/remove helpers for controller and port devices. `serial_base_match_and_update_preferred_console()` supports console naming via `DEVNAME:ctrl.port`.
- Dependencies: generic driver core, fwnode/property helpers, IDA, module/bus infrastructure.
- Integration role: creates a bus namespace where controller and port devices can have their own drivers (`serial_ctrl.c`, `serial_port.c`) and PM policies, while reusing the parent UART device’s fwnode.
- Risks: initialization is deferred until `arch_initcall`; early callers get `-EPROBE_DEFER`. Device naming depends on `ctrl_id`/`port_id` correctness. Port-device ID allocation is local to each controller device.
- Study notes: the lifecycle is synthetic-device-oriented rather than UART-data-path-oriented; understanding this file clarifies why `uart_add_one_port()` now does more than tty registration.

## `sources/bpf-next/drivers/tty/serial/serial_core.c`
- Purpose: main Linux serial core TTY/UART glue: driver registration, open/close, TX buffering, termios, modem handling, RS485/ISO7816 ioctls, suspend/resume helpers, tty device attributes, console helpers, and port registration orchestration.
- Important symbols/configuration: `struct uart_state` management via `drv->state`; `uart_ops`-backed tty operations in `uart_ops`; `uart_register_driver()/uart_unregister_driver()`; `serial_core_register_port()/serial_core_unregister_port()` path; RS485 sanitization helpers; console parsing/setup helpers.
- Key mechanics: serial core allocates per-line state and xmit FIFO page, mediates locking via `port->mutex` and `port->lock`, and calls hardware-driver ops only through `uart_port` references. Port registration now also creates serial-base controller/port devices before TTY registration.
- Dependencies: tty core, console core, GPIO descriptors, PM runtime, OF/properties, security hooks, serial-base internal API.
- Integration role: all hardware drivers in this subset plug into this file via `uart_driver` + `uart_port` + `uart_ops`. It is the behavioral center for line discipline, ioctls, modem status, and userspace ABI.
- Risks: lifecycle is intricate, with separate port mutex, port spinlock, refcounted `uart_port_ref()`, tty-port state, PM state, and synthetic devices; bugs here affect every UART driver. RS485 config sanitization is centralized, so driver-specific assumptions must align with core policy. Some paths intentionally accept degraded behavior for admin tools (`setserial`) even after startup failures.
- Study notes: start with `uart_register_driver()`, `uart_add_one_port()` (implemented elsewhere), `serial_core_add_one_port()`, then open/startup and write/start_tx paths. The RS485 and suspend/resume sections are especially relevant for modern drivers.

## `sources/bpf-next/drivers/tty/serial/serial_ctrl.c`
- Purpose: trivial driver bound to serial-base controller devices; mainly enables runtime PM and exposes registration wrappers.
- Important symbols/configuration: `serial_ctrl_probe/remove()`, `serial_ctrl_register_port()/serial_ctrl_unregister_port()`, and the `serial_ctrl_driver` with name `"ctrl"`.
- Dependencies: serial-base bus, PM runtime, serial core registration helpers.
- Integration role: gives each synthetic controller device a bound driver so PM/runtime-device-model hooks exist above the individual port devices.
- Risks: behavior is intentionally minimal; any controller-level policy beyond PM enable/disable must be added elsewhere.
- Study notes: this file is mostly plumbing. The real effect is that `uart_add_one_port()` routes through controller/port device registration instead of directly calling legacy serial-core helpers.

## `sources/bpf-next/drivers/tty/serial/serial_mctrl_gpio.c`
- Purpose: reusable helper layer for mapping modem-control lines (`CTS/DSR/DCD/RNG/RTS/DTR`) onto GPIOs, including IRQ-driven change detection for input lines.
- Important symbols/configuration: `struct mctrl_gpios`; static `mctrl_gpios_desc[]` mapping names, `TIOCM_*` bits, and GPIO directions; public helpers `mctrl_gpio_set/get/get_outputs/init/enable_ms/disable_ms_*`.
- Key mechanics: output GPIOs are updated in bulk with `gpiod_set_array_value()`. Input GPIOs can request IRQs on both edges; the shared handler updates cached modem state and calls `uart_handle_dcd_change()` / `uart_handle_cts_change()` under `port->lock`.
- Dependencies: gpiolib consumer API, IRQ core, serial core modem helpers, device properties.
- Integration role: lets UART drivers offload GPIO-backed modem control instead of implementing bespoke GPIO + IRQ logic.
- Risks: IRQ mode and driver-native modem-status handling must not both act on the same lines; `gpiod_get_value()` is used directly, so callers need suitable GPIO context assumptions; naming/property presence controls discovery one line at a time.
- Study notes: the split between `init_noauto()` and `init()` matters: the former only acquires GPIOs, the latter also wires IRQ handling.

## `sources/bpf-next/drivers/tty/serial/serial_mctrl_gpio.h`
- Purpose: public helper API for modem-control GPIO support.
- Important symbols/configuration: `enum mctrl_gpio_idx`, opaque `struct mctrl_gpios`, full GPIOLIB API declarations plus stubbed no-op inline versions when `CONFIG_GPIOLIB` is disabled.
- Dependencies: device and GPIO descriptor types; forward-declared `uart_port`.
- Integration role: allows UART drivers to compile against a uniform API regardless of GPIOLIB configuration.
- Risks: callers must tolerate `NULL`/stub behavior on non-GPIOLIB builds; semantic differences between input and output helpers are not encoded in types.
- Study notes: this header is designed for conditional feature use without littering UART drivers with `#ifdef CONFIG_GPIOLIB`.

## `sources/bpf-next/drivers/tty/serial/serial_port.c`
- Purpose: driver and helpers for serial-base port devices, including runtime-PM behavior and firmware-property parsing for generic UART ports.
- Important symbols/configuration: `serial_port_runtime_suspend/resume()`, `serial_base_port_startup/shutdown()`, exported `uart_add_one_port()/uart_remove_one_port()` wrappers, and `uart_read_port_properties()` / `uart_read_and_validate_port_properties()`.
- Key mechanics: runtime PM only considers pending TX; suspend returns `-EBUSY` if the xmit FIFO is non-empty and retriggers TX. Property parsing reads `clock-frequency`, `reg-shift`, `reg-io-width`, `reg-offset`, FIFO size, no-loopback flag, serial alias, and IRQ information from firmware/platform resources.
- Dependencies: serial-base bus, serial core, PM runtime, OF/platform/PNP/property helpers.
- Integration role: this file is where a serial-base port device gets bound and where the long-standing `uart_add_one_port()` API now enters the new controller/port device stack.
- Risks: runtime PM logic explicitly ignores RX activity; property parsing mutates `mapbase/mapsize` and may validate or default them depending on which exported helper is used, so callers must initialize fields carefully.
- Study notes: if you are tracing modern serial port registration in this tree, `uart_add_one_port()` now lands here first, not directly in older serial-core code paths.
