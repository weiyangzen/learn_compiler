## `sources/bpf-next/drivers/thunderbolt/usb4.c`
Purpose: core USB4/Thunderbolt router and port operations layer. It wraps low-level config-space and sideband transactions into higher-level services for router setup, wake/sleep, NVM/DROM access, retimer management, bandwidth/credit handling, DP resource control, USB3/PCIe adapter tuning, and asymmetric link changes.

Important symbols/configuration: `USB4_DATA_DWORDS` caps router/sideband payloads at 16 dwords; `usb4_native_switch_op()` and `__usb4_switch_op()` are the central router-op path, optionally delegating through `sw->tb->cm_ops->usb4_switch_op`; `usb4_port_sb_read()/write()/op()` implement USB4 sideband register access and opcode polling; `usb4_switch_*nvm*` and `usb4_port_retimer_*nvm*` implement firmware read/write/authentication flows; `usb4_switch_credits_init()` parses buffer-allocation metadata into `sw->{max,min}_*credits`; DP/USB3/PCIe helpers program adapter capability/status registers (`ADP_DP_*`, `ADP_USB3_*`, `ADP_PCIE_*`).

Dependencies: heavily depends on `tb.h`/`sb_regs.h` register definitions, `tb_sw_read/write`, `tb_port_read/write`, `tb_switch_wait_for_bit`, `tb_nvm_read_data`/`tb_nvm_write_data`, ACPI policy helpers (`tb_acpi_may_tunnel_*`, retimer power helpers elsewhere), PM helpers, and `usb4_port_device_add/remove()` from the companion port-device file.

Integration role: this is the implementation backbone for USB4-specific behavior used by switch enumeration, tunnel setup, sysfs-visible USB4 port devices, retimer firmware tooling, and XDomain link typing (`link_is_usb4()` feeds `usb4_port_configure_xdomain()`).

Risks: many paths require the caller to ensure correct topology state and locking; timeouts are hard-coded and failures degrade to generic `-EIO`/`-ETIMEDOUT`; NVM authenticate status must be fetched before any other router op or status is lost; several helpers silently treat unsupported proxy paths as native fallback; capability checks are inconsistent across families, so wrong-port callers get `-EINVAL` or false negatives rather than strong diagnostics.

Study notes: follow `usb4_switch_setup()`, `usb4_switch_configuration_valid()`, and credit/bandwidth helpers together with tunnel/path code to understand how policy becomes hardware programming. Retimer flows split between “router offline/online”, sideband opcodes, and NVM helpers.

## `sources/bpf-next/drivers/thunderbolt/usb4_port.c`
Purpose: exposes each USB4 port as a Linux device with sysfs controls and connector-component binding, mainly for link-type reporting and retimer offline/rescan service operations.

Important symbols/configuration: `connector_ops` creates bidirectional sysfs links between the USB4 port device and an external connector device; `link_show` reports `usb4`, `tbt`, or `none` based on upstream/remote/XDomain link state; `offline` and `rescan` sysfs attributes drive retimer access workflows through `usb4_port_offline()`, `usb4_port_online()`, and `tb_retimer_scan()`; `service_attr_is_visible()` hides offline/rescan unless `usb4->can_offline` is set.

Dependencies: relies on `tb.h` types, runtime PM, component framework, firmware-node helpers, and the router-offline/retimer helpers implemented in `usb4.c`. `usb4_usb3_port_match()` also ties USB3 firmware descriptions to USB4 port indices via `usb4_port_index()`.

Integration role: created per null/USB4-capable port by `usb4_switch_add_ports()` in `usb4.c`; gives userspace a device model anchor for wakeup policy, connector relationships, and offline retimer maintenance.

Risks: offline mode only works for disconnected ports and requires platform ACPI support to power retimers; `pm_runtime_get_sync()` return values are not checked before proceeding; `usb4_port_device_resume()` re-enters offline mode after system resume, so resume correctness depends on lower-level retimer/offline helpers being idempotent.

Study notes: read together with `usb4_switch_add_ports()/remove_ports()` and retimer sideband functions. The sysfs ABI here is small but operationally important.

## `sources/bpf-next/drivers/thunderbolt/xdomain.c`
Purpose: implements Thunderbolt/USB4 XDomain discovery and control-plane messaging between hosts, including the handshake state machine, property exchange, service enumeration, lane bonding coordination, and DMA path/HopID management APIs.

Important symbols/configuration: the state machine is driven by `xd->state` and delayed works (`state_work`, `properties_changed_work`) across states like `UUID`, `LINK_STATUS`, `PROPERTIES`, `ENUMERATED`, `ERROR`; `tb_xdomain_match()/copy()` define config-packet correlation; `tb_xdp_*_request/response()` implement concrete XDomain protocol messages; `update_property_block()` rebuilds locally exported property blocks from global `xdomain_property_dir`; `enumerate_services()` turns remote property directories into child `tb_service` devices; `tb_xdomain_lane_bonding_enable()` and related helpers manage dual-lane link bonding; `tb_xdomain_alloc_*_hopid()` expose bounded HopID allocation.

Dependencies: depends on the Thunderbolt control channel (`tb_ctl`, `tb_cfg_request_*`), UUID/property infrastructure, workqueues, runtime PM, lane adapter register helpers, device core, and bus/service plumbing. Global `xdomain_lock` serializes shared property/protocol-handler state and is explicitly ordered before per-`xd->lock`.

Integration role: this is the host-to-host discovery layer above raw route access. It turns a physical XDomain connection into a registered `thunderbolt_xdomain` device with sysfs attributes and child service devices, and exposes exported symbols for service drivers and path setup.

Risks: complex asynchronous retry/error behavior; message acceptance depends on strict length/UUID/route matching; property updates use generation numbers and may skip stale blocks; lane bonding can partially fail and falls back to single-lane enumeration; request handling is workqueue-based, so timing and state races matter; several code paths assume the topology object still exists once queued.

Study notes: the highest-value reading path is `tb_xdomain_add()` -> `start_handshake()` -> `tb_xdomain_state_work()` plus `tb_xdp_handle_request()`. Service-driver integration lives around `tb_register_protocol_handler()`, `tb_register_service_driver()`, and property directory registration.

## `sources/bpf-next/drivers/tty/Kconfig`
Purpose: top-level configuration menu for the TTY subsystem and a wide range of tty/console/line-discipline drivers.

Important symbols/configuration: `CONFIG_TTY` gates the subsystem; `VT`, `VT_CONSOLE`, `UNIX98_PTYS`, `LEGACY_PTYS`, `LEGACY_TIOCSTI`, and `LDISC_AUTOLOAD` control core ABI and security posture; many driver options here map directly to objects built in `drivers/tty/Makefile`, including `MOXA_*`, `N_HDLC`, `PPC_EPAPR_HV_BYTECHAN`, `GOLDFISH_TTY`, `NULL_TTY`, `RPMSG_TTY`, and more. Submenus are pulled in via `source "drivers/tty/serial/Kconfig"` and later `hvc/` and `serdev/`.

Dependencies: uses standard Kconfig dependency/select mechanics (`PCI`, `PPC`, `RPMSG`, `HAS_IOPORT`, `PM_SLEEP`, etc.) to constrain platform drivers and optional console paths.

Integration role: this file determines which core tty objects and platform-specific drivers become part of the kernel build. Security- and ABI-relevant defaults include `TTY=y`, `UNIX98_PTYS=y`, `LEGACY_PTYS=y`, `LEGACY_TIOCSTI=y`, and `LDISC_AUTOLOAD=y`.

Risks: enabling legacy PTYs/TIOCSTI preserves compatibility but keeps old attack surface; some options are platform- or debug-only yet can silently affect console routing; `select` chains may pull in low-level infrastructure unexpectedly.

Study notes: cross-reference with `drivers/tty/Makefile` and per-driver Kconfig files to see how symbols map to objects and console infrastructure.

## `sources/bpf-next/drivers/tty/Makefile`
Purpose: build map for the tty subsystem.

Important symbols/configuration: `obj-$(CONFIG_TTY)` builds core tty objects (`tty_io.o`, `n_tty.o`, `tty_ldisc.o`, `tty_port.o`, etc.); `pty.o` is included for both `LEGACY_PTYS` and `UNIX98_PTYS`; subdirectories `vt/`, `serial/`, `hvc/`, and `serdev/` are conditionally included; platform drivers in this work item include `amiserial.o`, `ehv_bytechan.o`, `goldfish.o`, plus others.

Dependencies: directly reflects Kconfig symbol names. `obj-y += ipwireless/` makes that subtree unconditional within the tty directory once reached by the parent build.

Integration role: defines how the tty subtree composes into the kernel image and which files implement the configured features.

Risks: duplicate object inclusion of `pty.o` is intentional via two config symbols, but understanding resulting build conditions requires knowing kbuild de-dup semantics; unconditional subdirectory includes may hide additional scope outside this subset.

Study notes: use this as the index when navigating from Kconfig options to implementation files.

## `sources/bpf-next/drivers/tty/amiserial.c`
Purpose: tty/console driver for the Amiga built-in serial port, adapted from older generic serial code to Amiga-specific hardware registers and interrupts.

Important symbols/configuration: single global `serial_state` holds tty port, xmit ring, counters, modem-control shadows, and divisor state; RX/TX/vertical-blank IRQ handlers are `ser_rx_int`, `ser_tx_int`, `ser_vbl_int`; `change_speed()` programs `amiga_custom.serper`; tty ops cover classic serial behaviors including flow control, modem status, `TIOCMIWAIT`, serial struct ioctls, and optional kernel console (`sercons`) when `CONFIG_SERIAL_CONSOLE` is enabled.

Dependencies: depends on Amiga architecture headers/hardware globals (`amiga_custom`, `ciab`, IRQ IDs), tty core, serial core data structures/constants, platform driver registration, and console framework.

Integration role: registers `ttyS0` at minor 64 and optionally a boot/runtime serial console. It is a standalone legacy serial implementation rather than using `uart_port`/`uart_ops`.

Risks: old-style hand-rolled locking and interrupt masking; global singleton design means only one hardware port; several paths assume `info->tport.tty` is present; uses raw hardware register access and busy waits; error handling around IRQ setup/startup is intricate and permission-dependent (`CAP_SYS_ADMIN` fallback in `rs_startup()`).

Study notes: focus on `rs_startup()/rs_shutdown()`, IRQ handlers, and tty ops table. The code intentionally mirrors historical `serial.c`, so names like `IER`/`MCR` are software emulation, not literal 16550 hardware.

## `sources/bpf-next/drivers/tty/ehv_bytechan.c`
Purpose: ePAPR hypervisor byte-channel support spanning three interfaces: early debug console (`udbg`), normal printk console, and user-facing tty devices.

Important symbols/configuration: `struct ehv_bc_data` stores per-channel tty port, hypervisor handle, RX/TX IRQs, and TX circular buffer; `find_console_handle()` pulls stdout byte-channel info from device tree; `local_ev_byte_channel_send()` pads short transfers to the hypervisor ABI’s fixed minimum; console path uses `ehv_bc_console_write()`, tty path uses `ehv_bc_tty_*` ops plus `ehv_bc_tx_dequeue()` and RX/TX ISRs; early console is gated by `CONFIG_PPC_EARLY_DEBUG_EHV_BC`.

Dependencies: requires PowerPC ePAPR hypervisor calls (`ev_byte_channel_*`), OF/device-tree parsing, tty core, console framework, IRQ management, and platform driver matching on `"epapr,hv-byte-channel"`.

Integration role: bridges hypervisor byte channels into Linux console and tty infrastructure. The device-tree stdout byte channel becomes both preferred console and tty index 0, while other compatible nodes become additional `/dev/ttyEHV*` devices.

Risks: RX/TX flow control is emulated by enabling/disabling Linux IRQs because the underlying channel cannot mask interrupts itself; TX room reporting must stay consistent with the circular buffer contract; console writes spin until space is available; activation requests IRQs on first tty-port activation, so repeated open/close behavior depends on tty-port lifecycle correctness.

Study notes: separate the three layers mentally: `udbg`, console, tty. The key runtime path is buffer enqueue in `ehv_bc_tty_write()` plus deferred hypervisor drain in `ehv_bc_tx_dequeue()`.

## `sources/bpf-next/drivers/tty/goldfish.c`
Purpose: tty and console driver for the Goldfish/Ranchu emulator serial device.

Important symbols/configuration: register layout is defined by `GOLDFISH_TTY_REG_*`; `goldfish_tty_rw()` abstracts I/O, using direct virtual addresses for legacy Goldfish and DMA-mapped physical addresses when `GOLDFISH_TTY_REG_VERSION > 0` (Ranchu); per-line state lives in `struct goldfish_tty`; `goldfish_tty_interrupt()` pulls available bytes into the tty flip buffer; each probed device also registers a console instance named `ttyGF`.

Dependencies: platform devices, MMIO, DMA API, tty core, console framework, OF matching on `"google,goldfish-tty"`, and earlycon support when `CONFIG_GOLDFISH_TTY_EARLY_CONSOLE` is enabled.

Integration role: dynamically creates a shared tty driver on first probe, then registers one tty/console per platform device line. It is emulator-oriented infrastructure for guest serial I/O.

Risks: driver-wide arrays and line-count accounting are global and mutex-protected; `write_room()` returns a constant large value rather than hardware-backed space; `chars_in_buffer()` reads device `BYTES_READY`, which appears to reflect inbound availability rather than queued outbound bytes; console and tty registration happen per-device, so partial probe/remove ordering matters.

Study notes: the most important branch is versioned I/O behavior in `goldfish_tty_rw()`. Also note how the first probed device triggers driver allocation and later ones reuse global state.

## `sources/bpf-next/drivers/tty/hvc/Kconfig`
Purpose: configuration menu for generic hypervisor virtual console infrastructure and its back-end drivers.

Important symbols/configuration: `HVC_DRIVER` is the common core selected by back ends; `HVC_IRQ` is auxiliary IRQ support; platform options include `HVC_CONSOLE`, `HVC_OPAL`, `HVC_RTAS`, `HVC_IUCV`, `HVC_XEN`, `HVC_UDBG`, `HVC_DCC`, `HVC_RISCV_SBI`, and `HVCS`; several defaults are enabled on matching platforms (`HVC_OPAL`, `HVC_IUCV`, `HVC_XEN`, `HVC_XEN_FRONTEND`).

Dependencies: strongly platform-gated through `PPC_*`, `S390`, `XEN`, `ARM/ARM64`, `RISCV_SBI`, and related symbols. Many options `select HVC_DRIVER` and some also `select HVC_IRQ` or serial-console support.

Integration role: controls which hvc backend objects are built in `drivers/tty/hvc/Makefile`, and whether the generic hvc console infrastructure is present at all.

Risks: several options are debug/bring-up oriented (`HVC_UDBG`, `HVC_DCC`, `HVC_RISCV_SBI`) and can conflict with normal console expectations; `select`-driven infrastructure may be pulled in implicitly by platform configs.

Study notes: read alongside `hvc/Makefile` to map symbols to objects. The distinction between the generic core (`HVC_DRIVER`) and backend transports is central.

## `sources/bpf-next/drivers/tty/hvc/Makefile`
Purpose: build map for hvc (hypervisor virtual console) backends and shared infrastructure.

Important symbols/configuration: `hvc_console.o` is built under `CONFIG_HVC_DRIVER`; `hvc_irq.o` under `CONFIG_HVC_IRQ`; platform backends include `hvc_vio.o`/`hvsi_lib.o`, `hvc_opal.o`, `hvsi.o`, `hvc_rtas.o`, `hvc_dcc.o`, `hvc_xen.o`, `hvc_iucv.o`, `hvc_udbg.o`, `hvc_riscv_sbi.o`, and `hvcs.o`.

Dependencies: pure Kbuild symbol-to-object mapping derived from `hvc/Kconfig`.

Integration role: this file is the concise index of which object implements each hvc Kconfig choice and which helpers (`hvsi_lib.o`) are shared.

Risks: shared helper reuse (`hvsi_lib.o`) means behavior can span multiple configs; understanding final linkage requires the selected symbol set from platform configuration.

Study notes: use as the navigation map when tracing any hvc option from Kconfig into code.
