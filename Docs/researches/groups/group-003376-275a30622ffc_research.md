## `sources/bpf-next/drivers/tty/pty.c`
- **Purpose:** Core pseudo-terminal implementation for both legacy BSD PTYs and Unix98 `/dev/ptmx`/`devpts` PTYs. It creates master/slave pairs, mediates data flow via tty flip buffers, and handles PTY-specific ioctls and packet mode.
- **Important symbols/config:** `CONFIG_LEGACY_PTYS`, `CONFIG_UNIX98_PTYS`; global drivers `ptm_driver`/`pts_driver`; `devpts_mutex`; core ops like `pty_open()`, `pty_close()`, `pty_write()`, `pty_set_pktmode()`, `ptmx_open()`, `pty_common_install()`.
- **Dependencies:** TTY core (`tty_driver`, `tty_port`, flip buffers, line discipline callbacks), `devpts` APIs (`devpts_new_index`, `devpts_pty_new`, `devpts_kill_index`), poll/wakeup paths, signal delivery (`kill_pgrp`, `tty_vhangup`), and compat ioctl handling.
- **Integration role:** Acts as the PTY backend registered at boot via `device_initcall(pty_init)`. Legacy drivers expose fixed major/minor nodes; Unix98 registers `ptm`/`pts` tty drivers plus the `/dev/ptmx` char device and corresponding `tty_operations`.
- **Risks:** Many state transitions depend on paired `tty->link` validity and flag discipline (`TTY_IO_ERROR`, `TTY_OTHER_CLOSED`, `TTY_PTY_LOCK`). Packet mode uses locking/memory barriers and is easy to break. `ptmx_open()` error unwinding relies on tty/devpts lifetime rules being exact.
- **Study notes:** Follow the pair lifecycle in order: `ptmx_open()`/`pty_common_install()` -> `pty_open()` -> data path (`pty_write`, `pty_unthrottle`) -> control path (`set_termios`, `resize`, ioctls) -> teardown (`pty_close`, `pty_unix98_remove`, `pty_cleanup`).

## `sources/bpf-next/drivers/tty/rpmsg_tty.c`
- **Purpose:** Exposes RPMsg channels named `"rpmsg-tty"` as Linux tty devices so userspace can treat RPMsg endpoints like serial ports.
- **Important symbols/config:** `RPMSG_TTY_NAME`, `MAX_TTY_RPMSG`, `tty_idr`/`idr_lock`, `struct rpmsg_tty_port`, `rpmsg_tty_cb()`, `rpmsg_tty_probe()/remove()`, `rpmsg_tty_write()`.
- **Dependencies:** RPMsg bus (`struct rpmsg_driver`, `rpmsg_trysend`, `rpmsg_get_mtu`), tty core (`tty_port`, flip buffer insertion, `tty_port_register_device`), IDR allocation for dynamic tty indices.
- **Integration role:** Module init allocates/registers a dynamic tty driver, then registers an RPMsg driver. Each RPMsg device instance becomes a `/dev/ttyRPMSG*` endpoint backed by a `tty_port`.
- **Risks:** No flow control beyond RPMsg MTU/availability. `rpmsg_tty_write()` may return short writes or `-ENOMEM` from `rpmsg_trysend()`. `rpmsg_tty_install()` assumes the `tty->index` still resolves in the IDR.
- **Study notes:** The data path is asymmetric: inbound RPMsg frames go through `rpmsg_tty_cb()` into flip buffers; outbound tty writes are sliced to `rpmsg_get_mtu()` and sent non-blockingly.

## `sources/bpf-next/drivers/tty/serdev/Kconfig`
- **Purpose:** Kconfig entry point for the serial device bus abstraction and its tty-port-backed controller adapter.
- **Important symbols/config:** `SERIAL_DEV_BUS` (tristate bus core), `SERIAL_DEV_CTRL_TTYPORT` (bool tty-port controller bridge), `depends on TTY`, `depends on SERIAL_DEV_BUS != m`, `default y`.
- **Dependencies:** TTY is required for the tty-port bridge; the bridge cannot be modular if the bus core is built as a module.
- **Integration role:** Controls whether `serdev.o` and `serdev-ttyport.o` are built and whether common tty drivers can host serdev clients.
- **Risks:** The `SERIAL_DEV_CTRL_TTYPORT` dependency on `SERIAL_DEV_BUS != m` is easy to overlook when debugging missing symbols or build combinations.
- **Study notes:** This file is small, but it defines the build-time split between the abstract serdev bus and the tty-backed controller implementation.

## `sources/bpf-next/drivers/tty/serdev/Makefile`
- **Purpose:** Build rules for the serdev core and tty-port adapter.
- **Important symbols/config:** `serdev-objs := core.o`; `obj-$(CONFIG_SERIAL_DEV_BUS) += serdev.o`; `obj-$(CONFIG_SERIAL_DEV_CTRL_TTYPORT) += serdev-ttyport.o`.
- **Dependencies:** Directly maps the Kconfig symbols onto object inclusion.
- **Integration role:** Produces the `serdev` bus object and optionally the tty-port controller glue.
- **Risks:** None in logic; the main value is confirming object composition and symbol boundaries.
- **Study notes:** `serdev.o` is just `core.o` here, so all bus behavior lives in `core.c`.

## `sources/bpf-next/drivers/tty/serdev/core.c`
- **Purpose:** Implements the serial device bus: controller/device allocation, registration, matching, enumeration from OF/ACPI, runtime PM, and synchronous/asynchronous write helpers.
- **Important symbols/config:** `serdev_bus_type`, `serdev_device_add/remove/open/close/write*`, `serdev_controller_alloc/add/remove`, `__serdev_device_driver_register()`, `ctrl_ida`, `is_registered`.
- **Dependencies:** Linux device model/bus core, OF and ACPI enumeration, runtime PM, PM domains, completions/mutexes, x86 Apple quirk support, `linux/serdev.h`.
- **Integration role:** Sits between controller providers and client drivers. Controllers register on the `"serial"` bus; child serdev devices are instantiated from DT/ACPI and then matched to `serdev_device_driver` instances.
- **Risks:** Only one slave per controller is supported (`ctrl->serdev` singleton). `serdev_device_write()` depends on controller callbacks correctly invoking `serdev_device_write_wakeup()`. Enumeration behavior differs by firmware model and includes quirks/blacklists.
- **Study notes:** Key flows are controller registration (`serdev_controller_add()`), enumeration (`of_serdev_register_devices()` / `acpi_serdev_register_devices()`), and client I/O (`serdev_device_write()` loop with completion-based backpressure).

## `sources/bpf-next/drivers/tty/serdev/serdev-ttyport.c`
- **Purpose:** Bridges a `tty_port` into a `serdev_controller`, allowing ordinary tty drivers to expose serial-attached devices through the serdev bus.
- **Important symbols/config:** `struct serport`, `client_ops` (`ttyport_receive_buf`, `ttyport_write_wakeup`), `ctrl_ops` (`ttyport_open`, `ttyport_write_buf`, baud/parity/flow-control ops), `serdev_tty_port_register()/unregister()`.
- **Dependencies:** serdev core, tty port client callbacks, tty open/close/termios operations, modem-control and break callbacks when supported by the tty backend.
- **Integration role:** Adapts controller-side serdev operations onto an underlying tty instance opened by `tty_init_dev()`. It also feeds received tty data back into `serdev_controller_receive_buf()`.
- **Risks:** Assumes the tty driver provides functional `open`/`close`/`write`; unsupported modem or break hooks return `-EOPNOTSUPP`. Active-state tracking via `SERPORT_ACTIVE` gates both RX and TX paths.
- **Study notes:** `ttyport_open()` forces a known raw UART-like termios configuration before marking the link active; this is the main policy layer in the adapter.

## `sources/bpf-next/drivers/tty/serial/21285.c`
- **Purpose:** UART driver for the Intel/DEC 21285 “Footbridge” serial hardware, implemented on top of `serial_core`.
- **Important symbols/config:** `serial21285_ops`, `serial21285_port`, IRQ handlers `serial21285_rx_chars()`/`serial21285_tx_chars()`, console support under `CONFIG_SERIAL_21285_CONSOLE`, hardware bit definitions for RX status and line control.
- **Dependencies:** `serial_core`, architecture-specific registers/macros from `dec21285.h`, machine IRQ definitions, console infrastructure.
- **Integration role:** Registers one `uart_driver`/`uart_port` pair (`ttyFB`) and optionally a boot/runtime console. Hardware access is direct through memory-mapped CSR macros.
- **Risks:** Uses `uart_port.private_data` bit packing for RX/TX enable state, which is compact but non-obvious. Hardware behavior is highly SoC-specific, especially divisor/termios programming and CSR access.
- **Study notes:** The receive path is traditional `uart_insert_char()` + flip push; `serial21285_set_termios()` is the main place to understand baud calculation, error masks, and hardware register layout.

## `sources/bpf-next/drivers/tty/serial/8250/8250.h`
- **Purpose:** Internal header for the 8250 subsystem: shared structs, capability/bug flags, helper APIs, inline register accessors, and conditional DMA/PNP/RSA support.
- **Important symbols/config:** `struct uart_8250_dma`, `struct serial8250_config`, `UART_CAP_*`, `UART_BUG_*`, `serial_lsr_in()`, `serial8250_set_THRI()/clear_THRI()`, DMA helpers, MCR/MSR/TIOCM conversion helpers.
- **Dependencies:** `serial_8250.h`, `serial_core.h`, DMA engine API, GPIO modem-control helper, architecture-specific conditionals.
- **Integration role:** Common contract for the generic core plus per-platform 8250 drivers. Many drivers in this subset rely on these helpers rather than reimplementing register semantics.
- **Risks:** Inline helpers encode important locking assumptions, especially THRI manipulation and runtime-PM guard usage. Capability/bug flags materially change core behavior.
- **Study notes:** Treat this as the map for the 8250 family: DMA plumbing, port feature flags, and register translation helpers are all centralized here.

## `sources/bpf-next/drivers/tty/serial/8250/8250_accent.c`
- **Purpose:** Minimal platform registration shim for Accent Async 8250 serial cards.
- **Important symbols/config:** `accent_data[]` with two `SERIAL8250_PORT()` entries; `accent_device` targeting platform driver `"serial8250"` with `PLAT8250_DEV_ACCENT`.
- **Dependencies:** Generic `serial8250` platform-data interface.
- **Integration role:** Instantiates a platform device whose `platform_data` describes fixed I/O ports and IRQs; the generic 8250 platform driver does the real work.
- **Risks:** Static legacy resources only; correctness depends entirely on the probed hardware matching these fixed addresses/IRQ.
- **Study notes:** This is representative of the tiny “probe module” style drivers in the 8250 tree.

## `sources/bpf-next/drivers/tty/serial/8250/8250_acorn.c`
- **Purpose:** Registers Acorn expansion-card serial hardware as one or more 8250 ports.
- **Important symbols/config:** `struct serial_card_type`, `struct serial_card_info`, `serial_card_probe()/remove()`, card descriptors `atomwide_type` and `serport_type`, `serial_cids[]`.
- **Dependencies:** Acorn ecard subsystem, `serial8250_register_8250_port()`, memory-mapped UART access with `regshift = 2`.
- **Integration role:** Detects supported expansion cards, maps the card resource, then registers each port with the 8250 core using the card-specific offset/uartclk metadata.
- **Risks:** Multiport registration is best-effort; individual `serial8250_register_8250_port()` failures are stored per port but not deeply handled. Removal depends on valid `info->ports[]` bookkeeping.
- **Study notes:** Good example of translating board/card metadata into repeated 8250 registrations.

## `sources/bpf-next/drivers/tty/serial/8250/8250_aspeed_vuart.c`
- **Purpose:** 8250-based driver for Aspeed’s BMC-side virtual UART, including host-facing LPC/SIRQ configuration and custom RX throttling.
- **Important symbols/config:** `struct aspeed_vuart`, sysfs attrs `lpc_address`, `sirq`, `sirq_polarity`, `aspeed_vuart_handle_irq()`, custom startup/shutdown, throttle/unthrottle timer, DT properties like `aspeed,lpc-io-reg`, `aspeed,lpc-interrupts`, `aspeed,sirq-polarity-sense`.
- **Dependencies:** 8250 core, sysfs, DT/regmap/syscon, timer API, optional clock provider, platform resources.
- **Integration role:** Registers a `PORT_ASPEED_VUART` port with custom IRQ handling and exposes policy knobs to userspace for how the host sees the emulated UART on the LPC bus.
- **Risks:** The driver deliberately bypasses normal flip-buffer throttling because hardware can overrun it; custom timer-based unthrottling is subtle. Sysfs writes directly change host-visible routing/polarity.
- **Study notes:** The most distinctive logic is `aspeed_vuart_handle_irq()`, which checks flip-buffer space before draining RX and proactively disables RX interrupts when buffers are full.

## `sources/bpf-next/drivers/tty/serial/8250/8250_bcm2835aux.c`
- **Purpose:** 8250-based driver for the BCM2835 auxiliary (“mini UART”) block, with RS485 hooks and clock/power management.
- **Important symbols/config:** `struct bcm2835aux_data`, `BCM2835_AUX_UART_CNTL_*`, RS485 helpers `bcm2835aux_rs485_start_tx()/stop_tx()`, ACPI software-node workaround with `"reg-offset"`, suspend/resume helpers.
- **Dependencies:** 8250 core, clock API, OF/ACPI matching, software nodes, PM ops, RS485 emulation helpers from the 8250 core.
- **Integration role:** Maps the mini-UART, fixes the effective `uartclk` by doubling the actual clock, registers it as a standard 8250 port, and manages clock gating around suspend.
- **Risks:** Baud-rate correctness depends on the special “clock times two” adjustment. The driver notes that hardware auto-RTS exists but is intentionally not used, especially because of RS485 interaction.
- **Study notes:** The ACPI path is notable: it adds a software node to compensate for firmware that exposes the broader AUX register range instead of the mini-UART subrange.

## `sources/bpf-next/drivers/tty/serial/8250/8250_bcm7271.c`
- **Purpose:** Broadcom-specific 8250 driver with optional baud-mux clock selection and a custom integrated UART DMA engine.
- **Important symbols/config:** `struct brcmuart_priv`, extensive `UDMA_*` register definitions, `brcmuart_arbitration()`, DMA init/start/stop paths, custom IRQ handlers `brcmuart_isr()`/`brcmuart_handle_irq()`, hrtimer timeout workaround, debugfs stats.
- **Dependencies:** 8250 core, DMA-coherent memory, clock API, hrtimers, debugfs, DT match data for SoC-specific baud-rate tables, platform IRQ/resources.
- **Integration role:** Wraps a normal 8250 port with Broadcom-specific acceleration and errata handling. It may use only base UART registers or a full set of extra DMA/arbitration regions.
- **Risks:** The DMA path is complex and stateful: arbitration, revision checks, ring/buffer sequencing, error interrupts, suspend/resume reinitialization. The false RX-timeout workaround also manipulates RTS/IER timing.
- **Study notes:** Read this in layers: probe/resource discovery, clock-rate selection (`set_clock_mux()`), DMA RX/TX engines, then special IRQ/timeout handling. Debugfs counters document known failure modes.

## `sources/bpf-next/drivers/tty/serial/8250/8250_boca.c`
- **Purpose:** Minimal legacy platform registration module for Boca multiport 8250 cards.
- **Important symbols/config:** `boca_data[]` contains sixteen fixed `SERIAL8250_PORT()` entries on IRQ 12; `boca_device` targets `"serial8250"` with `PLAT8250_DEV_BOCA`.
- **Dependencies:** Generic 8250 platform-data registration path.
- **Integration role:** Supplies a predefined multiport layout to the generic platform 8250 driver.
- **Risks:** Entirely static legacy assumptions; no probing or validation here.
- **Study notes:** Functionally the same pattern as `8250_accent.c`, but with a much larger static port table.

## `sources/bpf-next/drivers/tty/serial/8250/8250_ce4100.c`
- **Purpose:** CE4100-specific 8250 ISA/memory fixup code, including a workaround for missing TX interrupts.
- **Important symbols/config:** `ce4100_mem_serial_in()`, `ce4100_mem_serial_out()`, `ce4100_serial_fixup()`, `sdv_serial_fixup()`.
- **Dependencies:** CE4100 arch headers, fixmap/page setup for early mappings, `serial8250_set_isa_configurator()`.
- **Integration role:** It does not register a driver itself; instead it installs an ISA configurator callback that rewrites port accessors/capabilities for CE4100 UARTs.
- **Risks:** The TX-interrupt erratum workaround alters IIR interpretation by consulting IER/LSR. Early-printk fixup rewrites legacy port assumptions and is architecture-specific.
- **Study notes:** This is a platform quirk layer for the generic 8250 core, not a standalone probe driver.

## `sources/bpf-next/drivers/tty/serial/8250/8250_core.c`
- **Purpose:** Main generic 8250/16550 serial core: static port array, IRQ chaining, timer fallback, runtime registration/unregistration, console plumbing, and suspend/resume wrappers.
- **Important symbols/config:** `serial8250_ports[UART_NR]`, `serial8250_reg`, shared-IRQ bookkeeping via `struct irq_info` and `irq_lists`, `serial8250_register_8250_port()`, `serial8250_unregister_port()`, `serial8250_get_port()`, `early_serial_setup()`, `skip_txen_test`.
- **Dependencies:** UART/TTY core, shared IRQ APIs, timers, module params, runtime PM, 8250 helper layer from `8250.h`.
- **Integration role:** This is the backbone every platform 8250 variant plugs into. Platform drivers populate a `uart_8250_port` template; the core normalizes it, applies quirks/defaults, and exposes the tty port.
- **Risks:** Very stateful lifecycle. Shared IRQ list management, backup timer mode, console/runtime-PM interactions, and port reuse in `serial8250_register_8250_port()` are all subtle. Registration paths allow override of many low-level callbacks.
- **Study notes:** The two highest-value entry points are `serial8250_register_8250_port()` and `serial_link_irq_chain()`. They explain how per-platform shims become live tty ports.

## `sources/bpf-next/drivers/tty/serial/8250/8250_dfl.c`
- **Purpose:** Registers an Intel DFL FPGA UART feature as an 8250 port using DFH parameters for clock, FIFO, and register layout.
- **Important symbols/config:** DFH parameter IDs `CLK_FRQ`, `FIFO_LEN`, `REG_LAYOUT`; `dfh_get_u64_param_val()`, `dfl_uart_get_params()`, `dfl_uart_probe()/remove()`.
- **Dependencies:** DFL bus APIs (`dfh_find_param`, `struct dfl_device`), 8250 port registration, MMIO resource metadata from the DFL framework.
- **Integration role:** Converts FPGA feature metadata into a correctly typed and clocked `uart_8250_port`, then hands it to the generic 8250 core.
- **Risks:** Probe is strict: missing or malformed DFH parameters fail registration. Only register widths 2 and 4 bytes are accepted.
- **Study notes:** This file is mostly a translation layer from DFL metadata to 8250 registration inputs.

## `sources/bpf-next/drivers/tty/serial/8250/8250_dma.c`
- **Purpose:** Shared DMA-engine support for 8250 ports using the generic DMAEngine API.
- **Important symbols/config:** `serial8250_tx_dma()`, `serial8250_rx_dma()`, `serial8250_request_dma()`, `serial8250_release_dma()`, completion callbacks `__dma_tx_complete()` and `dma_rx_complete()`.
- **Dependencies:** DMAEngine, coherent/mapped DMA buffers, tty flip buffers, kfifo DMA helpers, 8250 THRI control helpers.
- **Integration role:** Optional acceleration layer used by 8250 platform drivers that populate `struct uart_8250_dma`. It manages channel acquisition, buffer mapping, RX/TX submission, and fallback wakeups.
- **Risks:** TX flush is intentionally asynchronous because callers may hold the uart spinlock; correctness depends on assumptions about termination completing before new submissions. RX completion must handle the case where a new DMA has already started.
- **Study notes:** The most important design point is that DMA is additive, not standalone: it still interacts with the standard 8250 interrupt-driven path via THRI toggling and LSR checks.

## `sources/bpf-next/drivers/tty/serial/8250/8250_dw.c`
- **Purpose:** Platform driver for Synopsys DesignWare APB UARTs using the 8250 core, with many SoC-specific quirks, clock handling, runtime PM, and optional DMA/RS485 support via the dw8250 library.
- **Important symbols/config:** `struct dw8250_data`, quirk flags `DW_UART_QUIRK_*`, custom serial accessors (`dw8250_serial_in/out*`), BUSY/LCR handling (`dw8250_idle_enter/exit`, `dw8250_check_lcr()`), `dw8250_handle_irq()`, clock notifier/workqueue, `dw8250_probe()`.
- **Dependencies:** 8250 core plus `8250_dwlib`, runtime PM, reset and clock frameworks, DMA filter setup, DT/ACPI match tables, workqueues.
- **Integration role:** Binds specific DW UART instances, adapts register width/endian/layout quirks, optionally wires DMA, then registers the port with the 8250 core. It also keeps `uartclk` synchronized with shared clock changes.
- **Risks:** The BUSY-detect/LCR rewrite logic is subtle and performance-sensitive. Clock rate changes are deferred via workqueue to avoid deadlocks. Quirk combinations materially alter accessors, IRQ handling, and termios behavior.
- **Study notes:** Understand it in three parts: register access/quirks, clock/PM handling, and generic-port registration. The dwlib supplies FIFO/RS485/divisor feature discovery on top of this.

## `sources/bpf-next/drivers/tty/serial/8250/8250_dwlib.c`
- **Purpose:** Shared helper library for DesignWare 8250 variants: extended-register access, fractional divisor support, RS485/addressing support, and feature discovery via CPR/UCV/DLF registers.
- **Important symbols/config:** `dw8250_do_set_termios()`, `dw8250_setup_port()`, `dw8250_get_divisor()/set_divisor()`, RS485 helpers (`dw8250_rs485_config`, `dw8250_rs485_set_addr`), extended register definitions like `DW_UART_DLF`, `DW_UART_TCR`, `DW_UART_CPR`.
- **Dependencies:** 8250 core and DesignWare-specific extended registers; property API for RS485 polarity.
- **Integration role:** Called from `8250_dw.c` to augment a generic 8250 port with DesignWare-specific capabilities like hardware RS485, fractional divisors, FIFO sizing, and IRDA/AFE capability bits.
- **Risks:** RS485/address register programming has ordering constraints around receive enable state. The code preserves firmware-programmed DLF and treats missing CPR specially, so feature discovery can vary by platform.
- **Study notes:** `dw8250_setup_port()` is the key routine: it decides whether the UART gets hardware RS485, fractional divisor hooks, and how large the FIFO is.

## `sources/bpf-next/drivers/tty/serial/8250/8250_dwlib.h`
- **Purpose:** Header for the shared DesignWare helper library.
- **Important symbols/config:** `struct dw8250_port_data` (line number, embedded DMA config, CPR override, DLF size, RS485 support flag), declarations for `dw8250_do_set_termios()` and `dw8250_setup_port()`, inline `dw8250_readl_ext()`/`dw8250_writel_ext()`.
- **Dependencies:** `8250.h`, MMIO helpers, `UPIO_MEM32BE` handling.
- **Integration role:** Shared contract between `8250_dw.c` and `8250_dwlib.c`; also centralizes endian-safe access to DW extended registers.
- **Risks:** Small file, but the `dw8250_port_data` layout is embedded in `uart_port.private_data`, so misuse would corrupt driver-private state assumptions.
- **Study notes:** This header defines the per-port private payload used by the DesignWare driver stack.

## `sources/bpf-next/drivers/tty/serial/8250/8250_early.c`
- **Purpose:** Early console support for 8250/16550-compatible UARTs before the full serial driver stack is initialized.
- **Important symbols/config:** `serial8250_early_in/out()`, `early_serial8250_setup()`, `early_serial8250_write()`, optional polling read path, multiple `EARLYCON_DECLARE` / `OF_EARLYCON_DECLARE` entries, `early_serial8250_rs2_setup()`.
- **Dependencies:** Earlycon/console framework, raw MMIO/IO-port access, basic UART register definitions, optional `CONFIG_CONSOLE_POLL`.
- **Integration role:** Lets boot arguments like `earlycon=uart8250,...` or matching DT compatibles provide console output/input before normal tty registration.
- **Risks:** Minimal initialization only; if `device->baud` is absent it assumes firmware already configured the UART and merely masks interrupts. Access paths depend on correct `iotype`/`regshift`.
- **Study notes:** This file is deliberately self-contained and avoids the full 8250 core; it exists to get bytes in/out as early as possible.

## `sources/bpf-next/drivers/tty/serial/8250/8250_em.c`
- **Purpose:** Renesas Emma Mobile-specific 8250 wrapper for a UART block with unusual register spacing and reset/update requirements.
- **Important symbols/config:** Custom register aliases `UART_DLL_EM`, `UART_DLM_EM`, `UART_HCR0_EM`, pseudo-offset `UART_FCR_EM`; custom accessors `serial8250_em_serial_in/out()`, `serial8250_em_reg_update()`, and custom divisor hooks.
- **Dependencies:** 8250 core, clock API, platform resources, EM-specific register semantics implemented in software.
- **Integration role:** Adapts the Emma Mobile UART register map into a normal `uart_8250_port` so the generic 8250 core can manage it.
- **Risks:** Register updates for FCR/LCR/MCR require a reset-and-restore sequence; getting this wrong would disturb live UART state. The custom accessors encode nonstandard offsets and widths.
- **Study notes:** The value here is in the register translation layer. Probe is straightforward once the custom accessors are in place.
