## `sources/bpf-next/drivers/usb/renesas_usbhs/rza2.c`
- Purpose: platform glue for Renesas USBHS on RZ/A2 and RZ/G2L-class SoCs; acquires the PHY, toggles suspend/PLL-related state, and exposes per-SoC `renesas_usbhs_platform_info`.
- Important symbols: `usbhs_rza2_hardware_init()` gets `phy_get(..., "usb")` and stores it in `usbhs_priv`; `usbhs_rza2_power_ctrl()` calls `phy_init()/phy_power_on()` on enable and `phy_power_off()/phy_exit()` on disable, while also manipulating `SUSPMODE` via `usbhs_bset(...)`; `usbhs_rza2_plat_info` and `usbhs_rzg2l_plat_info` differ mainly in `driver_param.has_new_pipe_configs`.
- Dependencies: Linux PHY API, platform device plumbing, and USBHS internal helpers/macros from `common.h` and `rza.h`.
- Integration role: this file is the SoC-specific callback bundle consumed by the generic Renesas USBHS core.
- Risks: enable path sets `SUSPM` and waits 100 us before `phy_power_on()` but does not undo `phy_init()` if `phy_power_on()` fails; disable path ignores return codes; `base` argument is unused here.
- Study notes: the only visible SoC distinction is the exported `driver_param`; RZ/A2 enables `has_new_pipe_configs`, RZ/G2L does not.

## `sources/bpf-next/drivers/usb/roles/Kconfig`
- Purpose: Kconfig entry point for the USB role-switch subsystem and the Intel xHCI-backed role-switch driver.
- Important configuration: `USB_ROLE_SWITCH` builds the common class/module (`roles.ko`); `USB_ROLES_INTEL_XHCI` depends on `ACPI && X86` and builds `intel-xhci-usb-role-switch`.
- Dependencies: Kconfig ties role-switch support to platforms with dual-role USB topology or separate mux/switch hardware.
- Integration role: gates compilation of both the common class in `class.c` and the Intel implementation.
- Risks: no hidden selects for general USB core are shown here, so enabling this only adds the role-switch layer; platform drivers must still register switches explicitly.
- Study notes: the help text clarifies the model: the “switch” may be embedded in a DRD controller or may be an external mux.

## `sources/bpf-next/drivers/usb/roles/Makefile`
- Purpose: build wiring for the USB role-switch subsystem.
- Important configuration: `roles.o` is built from `class.o` when `CONFIG_USB_ROLE_SWITCH=y/m`; `intel-xhci-usb-role-switch.o` is built independently under `CONFIG_USB_ROLES_INTEL_XHCI`.
- Dependencies: straightforward Kbuild linkage to the Kconfig symbols above.
- Integration role: isolates common role-switch infrastructure from vendor-specific implementations.
- Risks: none in logic; the split means vendor drivers can exist only when the class support symbol is enabled.
- Study notes: `roles-y := class.o` shows the subsystem core is a single-source compilation unit in this subset.

## `sources/bpf-next/drivers/usb/roles/class.c`
- Purpose: implements the USB role-switch class device, registration API, sysfs exposure, firmware-node discovery, and module reference management.
- Important symbols: `struct usb_role_switch` stores callbacks (`set`, optional `get`), cached `role`, related devices, userspace-control flag, and an embedded `struct device`; exported APIs include `usb_role_switch_register()`, `usb_role_switch_unregister()`, `usb_role_switch_get()/put()`, `fwnode_usb_role_switch_get()`, `usb_role_switch_set_role()`, `usb_role_switch_get_role()`, and drvdata helpers.
- Dependencies: Linux device model, component framework, firmware-node/device-connection lookup, sysfs, uevents, module refcounting, and `linux/usb/role.h`.
- Integration role: central rendezvous point between role-switch providers and consumers; providers register a switch device, consumers locate it via parent/connection/fwnode and drive role changes through the exported API.
- Risks: `usb_role_switch_set_role()` returns `0` for `ERR_OR_NULL(sw)`, which suppresses misuse/failure; sysfs `role_store()` accepts boolean false as a synonym for `USB_ROLE_NONE`; cached-vs-hardware role behavior depends on whether provider supplies `.get`.
- Study notes: if the switch device has an fwnode, `component_add()` links it to a connector via `connector_ops`, creating reciprocal sysfs symlinks; userspace write access to `role` is entirely gated by `allow_userspace_control`.

## `sources/bpf-next/drivers/usb/roles/intel-xhci-usb-role-switch.c`
- Purpose: Intel SoC-specific USB role-switch driver that flips xHCI/DRD routing using MMIO registers and ACPI-global-lock coordination.
- Important symbols: `DUAL_ROLE_CFG0/CFG1` register definitions and bitfields (`SW_IDPIN`, `SW_VBUS_VALID`, `SW_SWITCH_EN`, `HOST_MODE`); `intel_xhci_usb_set_role()` writes CFG0 then polls CFG1 for completion; `intel_xhci_usb_get_role()` infers role from CFG0 bits; `intel_xhci_usb_probe()` maps MMIO, registers a `software_node`, fills `usb_role_switch_desc`, and enables runtime PM.
- Dependencies: ACPI global lock APIs, runtime PM, MMIO accessors, software node/fwnode support, and the role-switch class API.
- Integration role: a concrete provider of `usb_role_switch` for Intel Cherry Trail/Broxton-style designs where host and gadget paths are switched in platform hardware.
- Risks: `pm_runtime_get_sync()` return value is ignored in set/get paths; `software_node_register()` is global/static here, so lifetime assumptions matter; timeout handling only warns and returns `-ETIMEDOUT`; enable/disable behavior is altered by `sw_switch_disable` firmware property.
- Study notes: the driver intentionally preserves firmware-owned semantics on some systems by not forcing `DRD_CONFIG`/`SW_SWITCH_EN` unless `enable_sw_switch` is true.

## `sources/bpf-next/drivers/usb/serial/Kconfig`
- Purpose: top-level configuration menu for the USB serial core plus a large catalog of per-device converter drivers.
- Important configuration: `USB_SERIAL` enables the core; `USB_SERIAL_CONSOLE` requires built-in `USB_SERIAL=y`; `USB_SERIAL_GENERIC` and `USB_SERIAL_SIMPLE` add generic/simple helpers; many device drivers are tristates, some select support modules like `USB_EZUSB_FX2` or `USB_SERIAL_WWAN`.
- Dependencies: core depends on `TTY`; some child options have extra dependencies such as `PARPORT`, built-in-only console support, or WWAN helpers.
- Integration role: determines which `drivers/usb/serial/*.c` modules become available and which shared helpers are linked into `usbserial.o`.
- Risks: built-in-only requirement for console support is easy to miss; several options have cross-symbol dependency behavior that affects module composition.
- Study notes: this file is descriptive rather than algorithmic, but it is the authoritative map of supported USB serial chipsets in this subset.

## `sources/bpf-next/drivers/usb/serial/Makefile`
- Purpose: Kbuild map for the USB serial core and all converter drivers in this directory.
- Important configuration: `usbserial.o` is composed from `usb-serial.o`, `generic.o`, and `bus.o`, with `console.o` added when `CONFIG_USB_SERIAL_CONSOLE`; each converter source is bound to its Kconfig symbol.
- Dependencies: direct reflection of `serial/Kconfig`; `usb_wwan.o` is factored as a shared helper module behind `CONFIG_USB_SERIAL_WWAN`.
- Integration role: reveals the architectural split between shared core objects and per-chip drivers.
- Risks: none in code logic; but symbols like `USB_SERIAL_WWAN` build a helper object even though it is not user-visible in Kconfig.
- Study notes: useful for tracing which modules are standalone versus folded into the core aggregation.

## `sources/bpf-next/drivers/usb/serial/aircable.c`
- Purpose: USB serial driver for the AIRcable Bluetooth dongle, handling its framed 64-byte HCI-like transport.
- Important symbols: fixed VID/PID table; framing constants (`TX_HEADER_*`, `RX_HEADER_*`, `HCI_COMPLETE_FRAME`); `aircable_prepare_write_buffer()` prepends a 4-byte transmit header and drains `write_fifo`; `aircable_process_read_urb()` treats received data as 64-byte frames and strips headers when present.
- Dependencies: usb-serial core FIFO/write-buffer helpers, TTY flip buffer APIs, USB core IDs.
- Integration role: supplies a mostly generic single-port driver with custom framing rules but generic throttle/unthrottle.
- Risks: receive path decides `has_headers` once from the beginning of the URB and applies that to every 64-byte chunk; malformed or mixed-format URBs may be misparsed. Comments mention undocumented headerless overflow behavior, and the implementation intentionally uses a heuristic.
- Study notes: `calc_num_ports()` ignores the firmware-access interface by refusing interfaces without bulk-out endpoints.

## `sources/bpf-next/drivers/usb/serial/ark3116.c`
- Purpose: full-featured USB serial/IrDA driver for the ARK3116, modeled as a 16450-style UART behind vendor control transfers.
- Important symbols: `struct ark3116_private` caches UART-like register state and protects it with `hw_lock` plus `status_lock`; `ark3116_write_reg()/read_reg()` use magic vendor requests; `ark3116_set_termios()` maps termios into LCR/HCR/divisor programming; interrupt URB path updates MSR/LSR, while bulk read path attaches line-status-derived TTY flags.
- Dependencies: usb-serial core, generic modem-control helpers, UART register definitions from `linux/serial_reg.h`, interrupt and bulk URBs, TTY status counters.
- Integration role: richer than the simpler framing drivers; it exposes modem signals, break, hardware flow control, IrDA mode, and status waiting through usb-serial callbacks.
- Risks: many hardware details are reverse-engineered; numerous register writes ignore errors; comments explicitly note uncertainty about ordering between interrupt-reported LSR errors and bulk data, so per-byte error attribution is approximate.
- Study notes: the long trailing comment block is valuable ABI documentation for undocumented registers 8-F and explains why certain “magic” writes exist.

## `sources/bpf-next/drivers/usb/serial/belkin_sa.c`
- Purpose: USB serial driver for Belkin/Peracom/GoHubs single-port adapters using vendor control requests for line setup and control signals.
- Important symbols: `struct belkin_sa_private` tracks control-state shadowing, last line/modem status, and a `bad_flow_control` quirk keyed from `bcdDevice`; `belkin_sa_set_termios()` translates baud/parity/data bits/stop bits/flow control into `BSA_USB_CMD(...)` requests; interrupt URB updates MSR/LSR shadow state and bulk read applies error flags to input data.
- Dependencies: usb-serial core, device-specific constants from `belkin_sa.h`, TTY/termios helpers, interrupt URB status model.
- Integration role: classic usb-serial device driver with vendor-command configuration and shadowed modem-control state.
- Risks: `tiocmget()` reports shadowed state rather than a fresh device read; many configuration failures are only logged and do not necessarily roll back termios; older firmware gets `bad_flow_control`, masking `BELKIN_SA_FLOW_IRTS`.
- Study notes: the driver treats B0 specially by dropping DTR/RTS and disabling flow control, matching serial semantics.

## `sources/bpf-next/drivers/usb/serial/belkin_sa.h`
- Purpose: protocol/header definitions for the Belkin serial adapter family driver.
- Important symbols: VID/PID constants; vendor request IDs such as `BELKIN_SA_SET_BAUDRATE_REQUEST`, `SET_DTR`, `SET_RTS`, `SET_FLOW_CTRL`; encoding macros `BELKIN_SA_BAUD`, `STOP_BITS`, `DATA_BITS`; line-status and modem-status bit positions used by the interrupt pipe.
- Dependencies: consumed by `belkin_sa.c`.
- Integration role: centralizes the wire-level contract so the driver code stays readable.
- Risks: some features are explicitly unknown or guessed (`SET_MAGIC_REQUEST`, comments around flow flags), reflecting incomplete protocol knowledge.
- Study notes: `BELKIN_SA_BAUD(b)` is inverse-style (`230400 / b`), so the driver converts requested baud to the device’s divisor-like encoding rather than sending the baud directly.

## `sources/bpf-next/drivers/usb/serial/bus.c`
- Purpose: implements the `usb-serial` bus type used to bind usb-serial drivers to per-port child devices and expose dynamic ID management.
- Important symbols: `usb_serial_bus_type` with `.match/.probe/.remove`; `usb_serial_device_probe()` calls optional `port_probe()`, registers `ttyUSB*`, and brackets probe with `usb_autopm_get/put_interface()` to avoid runtime-PM races; `new_id` driver attribute feeds dynamic IDs into both the usb-serial driver dynid list and the underlying USB driver dynid list.
- Dependencies: Linux driver core, TTY registration, USB runtime PM, usbcore dynamic-ID helpers.
- Integration role: bridge layer between the USB enumeration side and the tty/port side of usb-serial.
- Risks: attach/remove sequencing relies on autopm success; if `tty_port_register_device()` fails, `port_remove()` is invoked only if the driver provided it. Dynamic IDs exist in two places and must stay consistent.
- Study notes: matching is intentionally trivial because port-to-driver assignment already happened earlier during serial probe.

## `sources/bpf-next/drivers/usb/serial/ch341.c`
- Purpose: serial driver for Winchiphead CH341/CH340-class devices, including baud programming, modem control, optional break simulation, and interrupt-driven modem-status tracking.
- Important symbols: vendor request constants (`CH341_REQ_*`), register constants (`DIVISOR`, `PRESCALER`, `LCR`, `FLOW_CTL`, `BREAK`), quirk flags (`LIMITED_PRESCALER`, `SIMULATE_BREAK`); `ch341_get_divisor()` computes the device-specific rate encoding; `ch341_set_baudrate_lcr()` handles version-sensitive line-control programming; `ch341_detect_quirks()` probes unsupported break-control devices; `ch341_break_ctl()` either writes real break bits or simulates a break by dropping baud and sending NUL.
- Dependencies: usb-serial core, vendor control-message helpers, tty/termios APIs, runtime-resume callback path via `reset_resume`.
- Integration role: more advanced than a pure UART wrapper because it adapts to multiple CH34x variants and firmware revisions at runtime.
- Risks: quirk detection depends on a specific read failure mode (`-EPIPE`); simulated break intentionally corrupts incoming data during the interval; several control operations log errors but keep partial state in memory.
- Study notes: chip version changes the meaning of LCR programming and one divisor bit; the driver comments are good documentation for those version splits.

## `sources/bpf-next/drivers/usb/serial/console.c`
- Purpose: built-in USB serial console support that lets `ttyUSB*` act as a kernel console.
- Important symbols: `usb_console_setup()` parses `console=ttyUSBx[,baudparitybitsflow]`, obtains a `usb_serial_port`, optionally constructs a fake `tty_struct` so device drivers with `set_termios()` can initialize correctly, opens the port, and marks it as console-active; `usb_console_write()` writes through the driver’s `.write()` callback and appends CR after LF.
- Dependencies: console core, tty core, usb-serial core, runtime PM/autopm, driver-provided `.open/.write/.set_termios`.
- Integration role: adapts ordinary usb-serial drivers to kernel-console semantics without requiring each driver to implement console logic.
- Risks: assumes the underlying driver’s `.write()` is callable in console context; setup uses a hand-built fake TTY and manual reference handling, so sequencing is delicate; only works when usb-serial core is built in.
- Study notes: registration is deferred until minor 0 appears, avoiding early console setup before any USB serial device exists.

## `sources/bpf-next/drivers/usb/serial/cp210x.c`
- Purpose: large, feature-rich driver for Silicon Labs CP210x converters, covering UART configuration, flow control, event-insertion mode, GPIO exposure, part-number/firmware quirks, and multi-variant support.
- Important symbols: `cp210x_serial_private` stores device-wide capabilities/quirks and optional GPIO chip state; `cp210x_port_private` stores per-interface state such as interface number, event parser state, and shadowed DTR/RTS/CRTSCTS; numerous USB request codes (`CP210X_SET_BAUDRATE`, `SET_LINE_CTL`, `GET_FLOW`, `EMBED_EVENTS`, vendor-specific part/GPIO queries); `cp210x_change_speed()`, `cp210x_set_flow_control()`, `cp210x_process_read_urb()`, GPIO init helpers, and `cp210x_determine_type()` are the main control paths.
- Dependencies: usb-serial core, USB control-message helpers, tty/termios, mutexes, optional `gpiolib`, device-specific configuration structs, and runtime USB interface numbering.
- Integration role: one of the usb-serial subsystem’s most complex vendor drivers, supporting many chip generations and packaging quirks under a single module.
- Risks: substantial behavior is variant-dependent and inferred from vendor protocols; some counterfeit/quirky devices disable event mode or flow control; GPIO semantics differ across parts and are partly emulated for open-drain “input” handling; many capability decisions depend on vendor reads succeeding.
- Study notes: the event-insertion parser (`CP210X_ESCCHAR` state machine) only activates when input parity checking is enabled, which is a notable design choice for balancing fidelity and compatibility.

## `sources/bpf-next/drivers/usb/serial/cyberjack.c`
- Purpose: usb-serial driver for the REINER SCT cyberJack reader, using interrupt notifications to schedule bulk reads and a staged frame-assembly transmit path.
- Important symbols: `struct cyberjack_private` tracks pending read bytes (`rdtodo`) and a multi-frame write buffer (`wrbuf`, `wrfilled`, `wrsent`); `cyberjack_read_int_callback()` interprets 4-byte interrupt announcements and kicks bulk-in URBs; `cyberjack_write()` accumulates a full protocol frame before submitting the first bulk-out URB; `cyberjack_write_bulk_callback()` continues sending remaining frame segments.
- Dependencies: usb-serial core, interrupt and bulk URBs, TTY flip buffer APIs, device-specific 3-byte length framing.
- Integration role: specialized reader driver that uses usb-serial mostly as a tty conduit while implementing its own framing and transfer scheduling.
- Risks: write path silently drops/reset buffers on overflow or submit failure; `write_room()` is a placeholder; interrupt protocol assumptions are hard-coded (`actual_length == 4 && data[0] == 0x01`).
- Study notes: unlike generic usb-serial drivers, this one does not use `usb_serial_generic_open()` and manages read/write URB choreography directly.

## `sources/bpf-next/drivers/usb/serial/cypress_m8.c`
- Purpose: driver family for several Cypress M8 HID-based serial devices, including Earthmate GPS, HID->COM adapters, UPS devices, and Nokia CA-42 V2, with interrupt-based data transport and HID feature-report configuration.
- Important symbols: module parameters `stats`, `interval`, `unstable_bauds`; `struct cypress_private` holds device type, packet format, write FIFO, line/control state, current status/config, baud rate, and communication health; `cypress_serial_control()` sends or retrieves 5-byte HID feature reports for serial settings; `cypress_send()` formats interrupt-out packets in one of two packet layouts; `cypress_read_int_callback()` parses status/data packets, updates modem counters, and pushes received bytes.
- Dependencies: usb-serial core, HID-class control requests over USB control pipe, kfifo, tty/termios, device constants from `cypress_m8.h`.
- Integration role: a multi-device driver that abstracts several protocol variants behind shared packet/termios logic plus per-device probe quirks.
- Risks: comments explicitly call some GET_CONFIG operations unsafe for certain devices; many devices are low-speed or firmware-limited, so unsupported baud requests are rejected heuristically; communication failure flips `comm_is_ok` and effectively deadens the port.
- Study notes: packet-format selection is based on interrupt-out size unless overridden, and Earthmate devices forcibly use the separate-count format regardless.

## `sources/bpf-next/drivers/usb/serial/cypress_m8.h`
- Purpose: shared constants for the Cypress M8 serial driver.
- Important symbols: HID request IDs (`HID_REQ_GET_REPORT`, `SET_REPORT`); VID/PID definitions for supported devices; config request types `CYPRESS_SET_CONFIG` and `GET_CONFIG`; throttle flags; chip-type IDs; RS-232 control/status bits such as `CONTROL_DTR`, `CONTROL_RTS`, `CONTROL_RESET`, `UART_*`, and `CYP_ERROR`.
- Dependencies: consumed by `cypress_m8.c`.
- Integration role: documents the small protocol surface used for line-control packets and HID feature reports.
- Risks: symbolic meanings are protocol-specific and partly derived from app notes/comments rather than formal kernel abstractions.
- Study notes: the header makes clear that status bits are carried in byte 0 of the HID report, which explains the parsing structure in `cypress_m8.c`.
