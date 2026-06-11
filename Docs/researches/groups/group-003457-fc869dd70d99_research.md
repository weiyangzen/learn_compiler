## `sources/bpf-next/drivers/usb/serial/quatech2.c`
- Purpose: driver for 2nd-gen Quatech multiport USB serial adapters that multiplex all ports over one shared bulk-in and one shared bulk-out path.
- Important symbols: `qt2_serial_private` holds the shared read URB and current muxed port; `qt2_port_private` holds per-port write URB, shadow modem/line status, and locking; `qt2_device_details[]` maps product IDs to port counts; `qt2_process_read_urb()` parses the device’s in-band escape/control protocol.
- Configuration/protocol: vendor control requests (`QT2_GET_SET_UART`, `QT_SET_GET_REGISTER`, `QT2_GET_SET_QMCR`, `QT2_FLUSH_DEVICE`) implement UART config, modem control, RS232 mode, and flushes. Baud is converted through `calc_baud_divisor()` against `MAX_BAUD_RATE`.
- Dependencies/integration: plugs into usb-serial core via custom `open/close/write/write_room/set_termios/tiocm*` and custom attach/release logic. Read data is demultiplexed in software and pushed to tty flip buffers.
- Risks: the read path depends on exact parsing of escaped control bytes and `QT2_CHANGE_PORT`; malformed packets can mis-route data or lose status. Only one write URB exists per port, so throughput/backpressure is coarse. The shared read URB means mux state bugs affect all ports.
- Study notes: compare with `ssu100.c` for older Quatech protocol; focus on the in-band framing rules (`QT2_CONTROL_BYTE`, `QT2_CONTROL_ESCAPE`) and the shadow LSR/MSR update flow.

## `sources/bpf-next/drivers/usb/serial/safe_serial.c`
- Purpose: wrapper driver for “safe encapsulated serial” devices that add a 2-byte trailer with payload length and 10-bit CRC, optionally padding packets to max packet size.
- Important symbols: module params `safe` and `padded`; `crc10_table`, `CRC10_FCS`, `fcs_compute10()` implement the trailer CRC; `safe_process_read_urb()` validates/de-encapsulates reads; `safe_prepare_write_buffer()` adds trailer and optional padding.
- Configuration/protocol: `safe_startup()` verifies CDC/class/subclass descriptors and checks interface protocol for CRC-only vs CRC+padded mode.
- Dependencies/integration: relies heavily on usb-serial generic paths; only overrides `process_read_urb`, `prepare_write_buffer`, and `attach`.
- Risks: `length` is stored in `unsigned char` from `urb->actual_length`, so large URBs would truncate. `safe_process_read_urb()` logs every valid packet with `dev_info()`, which is unusually noisy. Padding uses `'0'` bytes, so protocol expectations matter.
- Study notes: this file is mostly a transport shim, not a modem/TTY policy driver; understand it as a framing layer around the generic usb-serial core.

## `sources/bpf-next/drivers/usb/serial/sierra.c`
- Purpose: full-featured Sierra Wireless modem driver with custom port counting, interface filtering, autosuspend handling, modem-signal tracking, and multi-URB RX/TX management.
- Important symbols: `sierra_intf_private` tracks suspend state, open ports, and in-flight writes; `sierra_port_private` tracks active/delayed anchors, outstanding URBs, RX URB arrays, and modem line state; `sierra_probe()` filters ignored interfaces via `driver_info`.
- Configuration: `nmea` module param can send vendor request `SWIMS_USB_REQUEST_SetNmea`; `sierra_calc_num_ports()` derives port count from interface endpoint layout; “high memory” interface lists increase URB counts.
- Dependencies/integration: custom `open/close/write/write_room/chars_in_buffer`, custom interrupt status handling in `sierra_instat_callback()`, and PM hooks `sierra_suspend()/resume()`. Uses usb-serial core only as a framework.
- Risks: suspend/resume correctness depends on the `active`/`delayed` anchors and `in_flight` accounting. Write throttling is heuristic (`outstanding_urbs` vs configured limit). Interface-number heuristics and alternate-setting selection are device-family specific and brittle.
- Study notes: this is a representative WWAN-style driver before the shared `usb_wwan` helper path; compare its suspend/write anchoring with `usb_wwan.c`.

## `sources/bpf-next/drivers/usb/serial/spcp8x5.c`
- Purpose: single-port SPCP8x5 USB-to-serial adapter driver using vendor requests for line control, UART format, and optional work-mode changes.
- Important symbols: `spcp8x5_private` stores per-port quirks and cached `line_control`; quirks come from `id_table[].driver_info` and disable modem-status or work-mode requests on broken variants.
- Configuration/protocol: `spcp8x5_set_termios()` maps standard tty settings to device-specific baud/data/parity/stop-bit codes and issues `SET_UART_FORMAT`; `spcp8x5_set_ctrl_line()` drives DTR/RTS through `SET_UART_STATUS`.
- Dependencies/integration: mostly standalone but uses `usb_serial_generic_open()` once device-specific init is complete. `probe()` stashes the matched `usb_device_id` so `port_probe()` can consume the quirk bits.
- Risks: unsupported baud rates log “using 9600” but leave the baud selector at its zero-initialized value, which does not obviously encode 9600. Devices with `SPCP825_QUIRK_NO_UART_STATUS` lose modem-status and carrier semantics entirely.
- Study notes: useful example of a minimal vendor-request serial driver with cached modem-control state and no custom read parser.

## `sources/bpf-next/drivers/usb/serial/ssu100.c`
- Purpose: Quatech SSU-100 single-port driver, older/simpler than `quatech2.c`, with vendor control transfers for port init, UART config, and modem control.
- Important symbols: `ssu100_initdevice()` performs board setup (power/mode/prebuffer/ATF); `ssu100_set_termios()` computes a divisor against `MAX_BAUD_RATE`; `ssu100_process_read_urb()` handles an optional 4-byte status prefix carrying LSR/MSR.
- Configuration/protocol: uses `QT_SET_GET_DEVICE`, `QT_SET_GET_REGISTER`, `QT_GET_SET_UART`, `QT_HW_FLOW_CONTROL_MASK`, and `QT_SW_FLOW_CONTROL_MASK`. `ssu100_port_private` caches `shadowLSR/shadowMSR`.
- Dependencies/integration: uses generic open/read infrastructure after device-specific init; provides custom `process_read_urb`, `set_termios`, `tiocm*`, and DTR/RTS handling.
- Risks: read parsing only recognizes a status header at the start of a packet, unlike the richer escape parsing in `quatech2.c`. Many control-message failures are only `dev_dbg()` logged, so field failures may be quiet.
- Study notes: this is a good baseline for the Quatech family before the shared multiport framing logic in `quatech2.c`.

## `sources/bpf-next/drivers/usb/serial/symbolserial.c`
- Purpose: interrupt-only driver for a Symbol USB barcode scanner that exposes scanner data as serial input.
- Important symbols: `symbol_private` tracks `throttled` and `actually_throttled`; `symbol_int_callback()` strips the device’s 1-byte length header and resubmits the interrupt URB unless throttled.
- Dependencies/integration: integrates through `read_int_callback`, `open/close`, and tty throttle/unthrottle hooks; there is no custom write path.
- Risks: throttle is binary and only affects URB resubmission, so flow control is coarse. Packets shorter than the 1-byte header are dropped as “short packet”.
- Study notes: very small driver; main value is understanding the throttle pattern around interrupt endpoints.

## `sources/bpf-next/drivers/usb/serial/ti_usb_3410_5052.c`
- Purpose: large TI 3410/5052 multiport serial driver covering boot-time firmware download, device reconfiguration, TI-specific UART control protocol, and per-port read/write/modem handling.
- Important symbols: `ti_device` is device-wide state (open mutex, port count, 3410 vs 5052, RS485-only flag); `ti_port` is per-port state (cached MCR/MSR, UART mode/base address, read/write state); `ti_uart_config`, `ti_port_status`, `ti_interrupt`, and firmware structs define the device ABI.
- Configuration/protocol: startup distinguishes boot vs active configurations, downloads firmware with `request_firmware()`, possibly resets the device, and requires the active config. UART control is done with `TI_SET_CONFIG`, `TI_OPEN_PORT`, `TI_START_PORT`, `TI_PURGE_PORT`, raw register writes via `TI_WRITE_DATA`, and 2-byte interrupt reports decoded in `ti_interrupt_callback()`.
- Dependencies/integration: implements nearly the full usb-serial driver surface: custom attach/release, open/close, kfifo-backed write path, read/write callbacks, throttle/unthrottle, `tx_empty`, `tiocm*`, break, and PM-ready shared interrupt handling.
- Risks: firmware availability is mandatory for boot-mode devices, so probe can intentionally fail with `-ENODEV` after download/reset. The protocol is endian- and layout-sensitive (`__be16`, packed structs). Open performs a duplicated open/start sequence around `usb_clear_halt()`, which looks like a hardware workaround and is easy to break during refactors.
- Study notes: one of the most protocol-heavy drivers in this subset. Follow `ti_startup()`, `ti_open()`, `ti_set_termios()`, `ti_send()`, and the firmware path first.

## `sources/bpf-next/drivers/usb/serial/upd78f0730.c`
- Purpose: Renesas uPD78F0730 USB-to-serial driver implemented almost entirely through simple vendor control commands.
- Important symbols: `upd78f0730_port_private` holds a mutex-protected cached `line_signals`; request structs encode the on-wire command packets; `upd78f0730_send_ctl()` is the central control-message helper.
- Configuration/protocol: `upd78f0730_set_termios()` emits `UPD78F0730_CMD_LINE_CONTROL` with supported baud/data/parity/stop-bit settings and forcibly disables unsupported hardware/software flow control. DTR/RTS and BREAK are all carried by `UPD78F0730_CMD_SET_DTR_RTS`.
- Dependencies/integration: uses generic bulk read/write open/close once the port-open control request succeeds. No modem-input status path is implemented beyond cached output signals.
- Risks: `upd78f0730_send_ctl()` treats any nonnegative OUT transfer result as success, not specifically a full-length transfer. `dtr_rts()` calls `upd78f0730_tiocmset()` through `port->port.tty`, so it assumes a live tty pointer.
- Study notes: very constrained hardware: supported baud list is explicit, flow control is intentionally unsupported, and the driver rewrites unsupported termios bits in place.

## `sources/bpf-next/drivers/usb/serial/usb-serial-simple.c`
- Purpose: bundle of trivial VID/PID-only drivers that rely entirely on usb-serial generic behavior.
- Important symbols: `DEVICE_N` and `DEVICE` macros generate per-device `usb_device_id` tables and `usb_serial_driver` instances; `serial_drivers[]` and `id_table[]` aggregate them for module registration.
- Configuration: only per-device distinction visible here is `num_ports`, e.g. `novatel_gps` uses 3 ports while most use 1.
- Dependencies/integration: everything beyond device matching comes from `usb-serial.c` generic defaults.
- Risks: because there are no device-specific callbacks, these bindings only work for devices compatible with the generic bulk/interrupt tty model.
- Study notes: useful as a catalog of “generic-enough” serial devices and as an example of how lightweight a usb-serial subdriver can be.

## `sources/bpf-next/drivers/usb/serial/usb-serial.c`
- Purpose: usb-serial core. It owns tty integration, minor allocation, endpoint discovery, port object lifecycle, dynamic registration of subdrivers, and default generic-operation wiring.
- Important symbols: global `serial_minors` IDR, `table_lock`, and `usb_serial_driver_list`; `usb_serial_port_get_by_minor()` returns a port with `disc_mutex` held and serial refcount bumped; `create_serial()/destroy_serial()` manage top-level lifetime.
- Integration flow: `usb_serial_probe()` finds the matching subdriver, runs optional subdriver `probe`, discovers endpoints, lets the subdriver compute port count, allocates `usb_serial_port` objects, wires URBs/buffers, runs `attach`, allocates minors, and registers `ttyUSB*` devices. `usb_serial_disconnect()` vhangups ttys, poisons URBs, unregisters ports, and calls subdriver `disconnect`.
- TTY/core interface: `serial_ops` delegates open/close/write/termios/modem-control to subdriver hooks, with USB runtime PM handled in `serial_port_activate()` and `serial_port_shutdown()`. `usb_serial_port_softint()` schedules deferred wakeups.
- Generic defaults: `usb_serial_operations_init()` fills missing hooks with `usb_serial_generic_*` implementations so simple drivers only need to override what is special.
- PM/registration: `__usb_serial_register_drivers()` creates one shared `struct usb_driver` for a module’s serial-driver array and wires suspend/resume/reset-resume through the core.
- Risks: endpoint-to-port mapping is positional unless a subdriver rewrites `epds`, so quirky hardware depends on careful subdriver fixups. Refcounting and `disc_mutex` are central to correctness. Attach callbacks returning `>0` are a special “device will disappear” path that callers need to understand.
- Study notes: this is the file that explains almost every subdriver’s shape. Read `usb_serial_probe()`, `serial_install()`, `serial_port_activate()`, and `usb_serial_operations_init()` first.

## `sources/bpf-next/drivers/usb/serial/usb-wwan.h`
- Purpose: shared declarations and per-port/interface state for WWAN-style usb-serial drivers.
- Important symbols: exported helper prototypes (`usb_wwan_open`, `usb_wwan_write`, `usb_wwan_tiocm*`, PM helpers); constants `N_IN_URB`, `N_OUT_URB`, `IN_BUFLEN`, `OUT_BUFLEN`; `usb_wwan_intf_private` and `usb_wwan_port_private`.
- Configuration/state: interface-private flags include `suspended`, `use_send_setup`, `use_zlp`, `in_flight`, and `open_ports`; port-private state includes URB arrays, `out_busy` bitset, delayed-anchor queue, cached modem-control signals, and per-URB TX timestamps.
- Dependencies/integration: this header is the contract between `usb_wwan.c` and modem-family drivers that delegate common WWAN serial behavior to it.
- Risks: structure layout and flag semantics are effectively a local ABI inside the subsystem; drivers sharing this helper must respect its assumptions about URB counts and buffer sizes.
- Study notes: read together with `usb_wwan.c`; the header alone tells you the shared concurrency model and resource footprint.

## `sources/bpf-next/drivers/usb/serial/usb_debug.c`
- Purpose: driver for USB debug cables and xHCI debug capability ports, with break emulation over a fixed 8-byte magic sequence.
- Important symbols: `USB_DEBUG_BRK[]` is the synthetic break pattern; `usb_debug_break_ctl()` writes it when break is asserted; `usb_debug_process_read_urb()` recognizes the same pattern and converts it to `usb_serial_handle_break()`.
- Dependencies/integration: otherwise uses generic usb-serial data paths. `usb_debug_init_termios()` disables echo/echonl to make the tty behave more like a raw console.
- Risks: a real payload equal to `USB_DEBUG_BRK` is indistinguishable from BREAK and will not be delivered as data. `debug_device` fixes `bulk_out_size` to 8, matching the cable packet size.
- Study notes: tiny driver, mostly showing how to layer special break semantics onto generic read/write behavior.

## `sources/bpf-next/drivers/usb/serial/usb_wwan.c`
- Purpose: shared implementation for GSM/WWAN usb-serial devices that need multiple RX/TX URBs, CDC-style DTR/RTS signaling, suspend queuing, and better throughput than the generic single-URB model.
- Important symbols: `usb_wwan_send_setup()` issues CDC `SET_CONTROL_LINE_STATE`; `usb_wwan_write()` stripes writes across `N_OUT_URB` buffers and anchors delayed URBs while suspended; `usb_wwan_open()/close()` manage multiple RX URBs and runtime-PM open-port accounting.
- Dependencies/integration: depends on `usb-wwan.h` private structs, tty flip buffers, runtime PM, and usb-serial port hooks. Drivers using this helper typically supply family-specific probe/setups but delegate common port behavior here.
- PM/concurrency: `usb_wwan_intf_private.susp_lock` protects suspend state, `in_flight`, and `open_ports`; delayed writes are replayed in `usb_wwan_resume()`.
- Risks: the file contains explicit locking caveats (`FIXME`) around cached modem-control state and `chars_in_buffer()` visibility. Writes may forcibly unlink an apparently stuck URB after 10 seconds, which is pragmatic but can lose context.
- Study notes: compare with `sierra.c`; this is the generalized WWAN pattern extracted into shared code.

## `sources/bpf-next/drivers/usb/serial/visor.c`
- Purpose: driver family for Handspring Visor, Palm OS, and Sony Clie USB devices, including multiple device variants that need different port-count and endpoint-layout handling.
- Important symbols: three `usb_serial_driver` instances (`handspring_device`, `clie_5_device`, `clie_3_5_device`); `visor_probe()` dispatches to Palm OS 3 vs 4 startup handlers via `id->driver_info`; `visor_calc_num_ports()` and `clie_5_calc_num_ports()` patch endpoint interpretation.
- Protocol/configuration: Palm/Visor enumeration uses vendor requests like `VISOR_GET_CONNECTION_INFORMATION`, `VISOR_REQUEST_BYTES_AVAILABLE`, `PALM_GET_EXT_CONNECTION_INFORMATION`, and `VISOR_CLOSE_NOTIFICATION`. `palm_os_3_probe()` extracts port roles and caches the reported port count in `usb_set_serial_data()`.
- Dependencies/integration: mostly generic data handling plus custom interrupt-in callback, open/close control requests, and endpoint rewrites before usb-serial port allocation finalizes.
- Risks: endpoint swapping for Treo/Kyocera and bulk-out aliasing for Clie 5 are device-specific hacks that depend on subtle hardware behavior. Some devices lie about their port layout; `visor_open()` explicitly errors if a requested higher-numbered port lacks `read_urb`.
- Study notes: this file is a good example of subdrivers mutating endpoint assignments before the core allocates ports.

## `sources/bpf-next/drivers/usb/serial/visor.h`
- Purpose: protocol and ID definitions shared by `visor.c` for Handspring/Palm/Sony-family devices.
- Important symbols: vendor/product IDs for all supported handhelds; vendor request codes such as `VISOR_GET_CONNECTION_INFORMATION` and `PALM_GET_EXT_CONNECTION_INFORMATION`; protocol structs `visor_connection_info` and `palm_ext_connection_info`.
- Integration role: provides the ABI description for the control transfers used during `visor_probe()` and close handling.
- Risks: packed protocol interpretation is implicit in the struct layouts; any mismatch with device firmware would break endpoint/port discovery.
- Study notes: read this before `visor.c` if you want the Palm/Visor enumeration logic to be legible.
