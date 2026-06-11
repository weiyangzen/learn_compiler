## `sources/bpf-next/drivers/input/serio/serio.c`
- Purpose: core `serio` bus implementation. It owns port/driver registration, matching, async event handling, sysfs attributes, PM hooks, and the exported helpers (`serio_register_port`, `serio_unregister_port`, `serio_open`, `serio_interrupt`, etc.).
- Important symbols/config: global `serio_mutex` serializes subsystem-wide topology changes; `serio_list` tracks ports; `serio_event_list` plus `serio_event_work` defer register/rescan/reconnect/attach work to `system_long_wq`; `serio_bus` defines `.match/.probe/.remove/.uevent/.pm`; per-port sysfs exposes `id/*`, `modalias`, `drvctl`, `bind_mode`, `firmware_id`.
- Dependencies/integration: depends on the driver core (`device_add`, `device_attach`, `driver_register`, `device_bind_driver`), module refcounting, and callback contracts from `struct serio` / `struct serio_driver`. Child ports are created from driver `connect()` paths and are walked/destroyed as a tree.
- Risks/study notes: locking is layered (`serio_mutex`, `serio->drv_mutex`, `serio->lock`) and central to correctness; event deduplication only removes back-to-back duplicates for the same object/type; disconnect/reconnect traversals mutate child topology while walking it; `manual_bind` on either port or driver suppresses normal auto-match, so sysfs-driven binding paths matter.

## `sources/bpf-next/drivers/input/serio/serio_raw.c`
- Purpose: exposes a raw byte-stream view of selected serio ports to userspace via `miscdevice`, emulating old `/dev/psaux`-style access.
- Important symbols/config: `struct serio_raw` holds a 64-byte ring buffer, client list, waitqueue, kref, and `dead` flag; `struct serio_raw_client` tracks per-open async notification state; `serio_raw_serio_ids` matches `SERIO_8042` / `SERIO_8042_XL`; driver is `manual_bind = true`.
- Dependencies/integration: plugs into the serio core as a `serio_driver`; uses `serio_open/close`, `serio_write`, `serio_get/set_drvdata`; surfaces device nodes through `misc_register`, preferring `PSMOUSE_MINOR` then falling back to dynamic minor.
- Risks/study notes: interrupt path drops bytes silently on queue-full by refusing to advance head when it would collide with tail; reads/writes mix `serio_pause_rx` and a global mutex for synchronization; disconnect sets `dead` and wakes sleepers, so userspace must handle `-ENODEV`/`EPOLLHUP`.

## `sources/bpf-next/drivers/input/serio/serport.c`
- Purpose: TTY line discipline (`N_MOUSE`) that turns a serial tty into a `serio` port for higher-level input/serio drivers.
- Important symbols/config: `struct serport` stores tty, waitqueue, current `serio`, decoded `serio_device_id`, spinlock, and lifecycle flags `SERPORT_BUSY/ACTIVE/DEAD`; `serport_ldisc_read()` allocates/registers the `serio` port and then blocks until hangup.
- Dependencies/integration: depends on TTY line-discipline callbacks (`open/close/read/ioctl/receive_buf/hangup/write_wakeup`) and serio helpers (`serio_register_port`, `serio_interrupt`, `serio_drv_write_wakeup`).
- Risks/study notes: only `CAP_SYS_ADMIN` may attach the discipline; `read()` is effectively the session lifetime and returns 0 only after the serio side dies; serial framing/parity flags are mapped into `SERIO_FRAME` / `SERIO_PARITY` before forwarding.

## `sources/bpf-next/drivers/input/serio/sun4i-ps2.c`
- Purpose: platform `serio` host driver for the Allwinner A10/sun4i PS/2 controller.
- Important symbols/config: register map/bit definitions for PS/2 global, line, FIFO, and clock registers; `struct sun4i_ps2data` owns MMIO base, clock, IRQ, spinlock, and embedded serio; `sun4i_ps2_open/close/write/interrupt` implement the serio transport.
- Dependencies/integration: platform driver matched by OF compatible `allwinner,sun4i-a10-ps2`; depends on clk API, IRQ API, MMIO, and serio core registration.
- Risks/study notes: error mapping in IRQ path is coarse (`SERIO_FRAME`, `SERIO_PARITY`, `SERIO_TIMEOUT` flags are derived from status bits); probe uses manual `ioremap`/`clk_get`/`request_irq` rather than devm cleanup; transmit waits up to 10 seconds polling FIFO-ready, so write latency can be large on broken hardware.

## `sources/bpf-next/drivers/input/serio/userio.c`
- Purpose: virtual serio device bridge controlled from userspace through `/dev/userio`.
- Important symbols/config: `struct userio_device` contains a userspace-facing ring buffer, waitqueue, mutex, running state, and owned `struct serio`; supported commands are `USERIO_CMD_REGISTER`, `USERIO_CMD_SET_PORT_TYPE`, and `USERIO_CMD_SEND_INTERRUPT`.
- Dependencies/integration: uses a miscdevice (`USERIO_MINOR`) for control/data exchange; once registered, the embedded serio port participates in normal serio matching and can receive bytes back through `userio_device_write()`.
- Risks/study notes: transmit-to-userspace buffer is only 16 bytes and overflow only logs a warning; registration is one-way per open fd (`running` gates type changes and unregister is deferred to release); userspace must set a nonzero `serio->id.type` before `REGISTER` or the port is rejected.

## `sources/bpf-next/drivers/input/serio/xilinx_ps2.c`
- Purpose: Device Tree platform driver exposing Xilinx XPS PS/2 hardware as a serio port.
- Important symbols/config: MMIO offsets and interrupt masks for the XPS2 block; `struct xps2data` stores IRQ, lock, remapped registers, sticky `flags`, serio pointer, and device pointer; `sxps2_write/open/close` provide serio callbacks.
- Dependencies/integration: matched by OF compatible `xlnx,xps-ps2-1.00.a`; uses OF address/IRQ parsing, `request_mem_region`, `ioremap`, big-endian MMIO helpers, and serio registration.
- Risks/study notes: error state is accumulated in `drvdata->flags` until a receive completes; probe/remove use explicit resource management and leak risk would come from missed failure edges; write path returns `-EAGAIN` if TX is full rather than blocking/retrying.

## `sources/bpf-next/drivers/input/sparse-keymap.c`
- Purpose: reusable helper library for sparse scan-code-to-event tables used by input drivers.
- Important symbols/config: lookup helpers (`sparse_keymap_entry_from_scancode`, `_from_keycode`, `_by_index`), setup API (`sparse_keymap_setup`), and reporting APIs (`sparse_keymap_report_entry`, `_report_event`).
- Dependencies/integration: works on `input_dev->keycode` storing a copied `struct key_entry[]` terminated by `KE_END`; configures `evbit/keybit/swbit/mscbit` and installs `getkeycode/setkeycode` callbacks on the input device.
- Risks/study notes: only `KE_KEY` entries participate in index-based keycode remapping; unknown scancodes intentionally emit `KEY_UNKNOWN` plus `MSC_SCAN` as a debugging aid; callers must provide a correctly terminated keymap array.

## `sources/bpf-next/drivers/input/tablet/Kconfig`
- Purpose: Kconfig menu for tablet-class input drivers in this subset.
- Important symbols/config: top-level `INPUT_TABLET`; per-driver toggles such as `TABLET_USB_ACECAD`, `TABLET_USB_AIPTEK`, `TABLET_USB_HANWANG`, `TABLET_USB_KBTAB`, `TABLET_USB_PEGASUS`, and `TABLET_SERIAL_WACOM4`.
- Dependencies/integration: USB drivers depend on `USB_ARCH_HAS_HCD` and `select USB`; the serial Wacom driver `select SERIO`; help text documents resulting module names.
- Risks/study notes: this file is purely build-time wiring; the serial tablet option is the only one here that pulls in the serio stack directly.

## `sources/bpf-next/drivers/input/tablet/Makefile`
- Purpose: maps tablet Kconfig symbols to built objects/modules.
- Important symbols/config: one-line `obj-$(CONFIG_...) += ...` entries for `acecad.o`, `aiptek.o`, `hanwang.o`, `kbtab.o`, `pegasus_notetaker.o`, and `wacom_serial4.o`.
- Dependencies/integration: directly reflects `tablet/Kconfig`; module object names match the help text.
- Risks/study notes: no composite objects here; each config symbol builds exactly one translation unit.

## `sources/bpf-next/drivers/input/tablet/acecad.c`
- Purpose: USB input driver for Acecad Flair / Acecad 302 tablets.
- Important symbols/config: `struct usb_acecad` owns URB, coherent 8-byte buffer, and input metadata; `usb_acecad_irq()` decodes proximity, X/Y, pressure, touch, stylus buttons; `id->driver_info` selects device-specific axis/pressure ranges.
- Dependencies/integration: standard USB interrupt-IN input driver using `usb_alloc_coherent`, `usb_fill_int_urb`, and `input_register_device`; matched by two USB IDs.
- Risks/study notes: packet parsing assumes fixed 8-byte reports; probe validates exactly one interrupt-IN endpoint; device naming/ranges branch on `driver_info`, so extending support means adding a new ID entry plus calibration block.

## `sources/bpf-next/drivers/input/tablet/aiptek.c`
- Purpose: large USB tablet driver for Aiptek HyperPen-family devices with runtime-programmable behavior and rich sysfs controls.
- Important symbols/config: `struct aiptek` holds USB transport, feature discovery, current/new settings, jitter state, macro-key tracking, and diagnostics; `aiptek_irq()` decodes six different report types; `aiptek_command/query/program_tablet()` implement HID control transfers to configure/report capabilities; many sysfs attributes stage changes into `newSetting` and commit on `execute`.
- Dependencies/integration: USB HID-class control messaging plus interrupt URB input reporting; driver exports a custom sysfs group via `usb_driver.dev_groups`; build/runtime parameters `programmableDelay` and `jitterDelay` seed device defaults.
- Risks/study notes: state machine is complex and highly device-specific; settings written via sysfs are not active until `execute`; initialization retries multiple programming delays and treats `ABS_X > 0` as a “sane response” heuristic; report parsing mixes absolute/relative modes, synthetic tilt/wheel injection, and macro key latching.

## `sources/bpf-next/drivers/input/tablet/hanwang.c`
- Purpose: USB driver for several Hanwang Art Master tablet variants.
- Important symbols/config: `features_array` keys off product ID to per-model packet length and axis/pressure ranges; `hanwang_parse_packet()` interprets tool transitions, pressure/tilt, and pad/wheel packets differently for `ART_MASTER_III`, `HD`, and `II`.
- Dependencies/integration: standard USB input path with coherent DMA buffer and interrupt URB; match rule uses vendor plus interface class/subclass/protocol rather than explicit per-product USB IDs.
- Risks/study notes: packet semantics are model-sensitive and branch heavily on `features->type`; unknown tool/data packets are only debug-logged; Art Master II is treated specially with forced stylus defaults and different pressure decoding.

## `sources/bpf-next/drivers/input/tablet/kbtab.c`
- Purpose: simple USB driver for the KB Gear JamStudio tablet.
- Important symbols/config: module parameter `kb_pressure_click` controls whether pressure is reported as `ABS_PRESSURE` (`-1`) or converted into `BTN_LEFT`; `kbtab_irq()` decodes fixed 8-byte packets into X/Y, right button, and pressure/click.
- Dependencies/integration: one interrupt-IN endpoint, coherent buffer, `input_register_device`, one USB device ID.
- Risks/study notes: the driver always reports `BTN_TOOL_PEN = 1`, so proximity/lift is not modeled; left-click behavior is compile/runtime policy rather than raw hardware reporting; packet format handling is minimal.

## `sources/bpf-next/drivers/input/tablet/pegasus_notetaker.c`
- Purpose: USB tablet driver for Pegasus Mobile Notetaker pen devices that require vendor control messages to enter XY mode.
- Important symbols/config: `pegasus_control_msg()` wraps HID `SET_REPORT`; `pegasus_set_mode()` sends `{0x80,0xb5,led,mode}`; `pegasus_parse_packet()` handles special button packets and normal XY pen packets; work item `init` re-sends init mode when the device button is pressed.
- Dependencies/integration: USB interrupt URB plus autosuspend support; uses `pm_mutex` and `is_open` to serialize open/suspend/resume/reset_resume flows.
- Risks/study notes: device button events schedule reinitialization asynchronously; “pen-up” is inferred from `x == 0 && y == 0`; probe only accepts interface 0 and requires endpoint packet size at least `NOTETAKER_PACKET_SIZE`.

## `sources/bpf-next/drivers/input/tablet/wacom_serial4.c`
- Purpose: serio driver for Wacom protocol IV serial tablets.
- Important symbols/config: command strings for model/config/coordinate queries and runtime setup; `struct wacom` stores command-response state, tablet capabilities, current tool, packet buffer, and parsed limits; `wacom_interrupt()` multiplexes ASCII command responses and 7-byte binary packets; `wacom_handle_model_response()` derives model-specific flags like `F_COVERS_SCREEN`, `F_HAS_STYLUS2`, `F_HAS_SCROLLWHEEL`.
- Dependencies/integration: binds to `SERIO_RS232` + `SERIO_WACOM_IV`, uses `serio_write/open/close`, and registers a normal input device after probing/initial setup.
- Risks/study notes: initialization depends on synchronous command/response exchanges with timeout fallback; the packet parser assumes 7-byte non-tilt protocol even though comments mention optional tilt bytes; model support is explicit and unsupported IDs fail connect.

## `sources/bpf-next/drivers/input/tests/Makefile`
- Purpose: build wiring for input KUnit tests.
- Important symbols/config: `obj-$(CONFIG_INPUT_KUNIT_TEST) += input_test.o`.
- Dependencies/integration: the test translation unit is only compiled when the Kconfig symbol is enabled.
- Risks/study notes: single-object mapping; no helper library split.

## `sources/bpf-next/drivers/input/tests/input_test.c`
- Purpose: KUnit coverage for selected input-core helpers and invariants.
- Important symbols/config: suite `input_core`; fixture `input_test_init/exit` allocates and registers a virtual input device; tests cover polling (`input_setup_polling`, interval getters), timestamps, `input_match_device_id`, and exclusive grabs.
- Dependencies/integration: depends on KUnit plus public input-core APIs; uses `BUS_VIRTUAL` device IDs and two key capabilities as the test fixture.
- Risks/study notes: tests are API-surface checks, not driver/hardware simulation; `input_test_grab()` exercises both busy and success paths but does not populate a full handler lifecycle.

## `sources/bpf-next/drivers/input/touch-overlay.c`
- Purpose: helper library for splitting touch input into overlay buttons and an optional reduced touchscreen area defined in firmware properties.
- Important symbols/config: `struct touch_overlay_segment` captures rectangle, optional keycode, pressed state, and tracking slot; `touch_overlay_map()` reads child nodes under `touch-overlay`; processing helpers are `touch_overlay_process_contact()`, `touch_overlay_sync_frame()`, and `touch_overlay_get_touchscreen_abs()`.
- Dependencies/integration: relies on `fwnode` property APIs, multitouch slot bookkeeping (`input_mt`, `input_mt_is_used`), and callers supplying a segment list tied to an `input_dev`.
- Risks/study notes: button regions are intentionally prioritized over touchscreen regions to allow overlap; only the first non-key segment is treated as the touchscreen area in helper logic; contact filtering mutates coordinates in place by subtracting touchscreen origin.

## `sources/bpf-next/drivers/input/touchscreen.c`
- Purpose: generic property parser and coordinate transformation helpers for touchscreen drivers.
- Important symbols/config: `touchscreen_parse_properties()` reads firmware properties like `touchscreen-min-x`, `touchscreen-size-x`, fuzz, max-pressure, `touchscreen-inverted-*`, and `touchscreen-swapped-x-y`; reporting helpers are `touchscreen_set_mt_pos()` and `touchscreen_report_pos()`.
- Dependencies/integration: uses generic device property APIs and input absinfo state; designed for both single-touch and multitouch by switching between `ABS_X/Y` and `ABS_MT_POSITION_X/Y`.
- Risks/study notes: inversion rewrites absinfo min/max to a zero-based range before later coordinate transforms; warnings are emitted if properties reference axes not enabled on the device; callers needing transformed coordinates without immediate reporting should preserve/use `struct touchscreen_properties`.

## `sources/bpf-next/drivers/input/touchscreen/88pm860x-ts.c`
- Purpose: platform touchscreen driver for the Marvell 88PM860x PMIC’s built-in resistive touchscreen block.
- Important symbols/config: `pm860x_touch_handler()` bulk-reads 8 measurement bytes, reconstructs X/Y/Z1/Z2, computes touch resistance/pressure, and reports `BTN_TOUCH`; `pm860x_touch_open/close()` enable/disable measurement bits; DT helper `pm860x_touch_dt_init()` programs GPADC/TSI timing and `res_x`.
- Dependencies/integration: depends on the `88pm860x` MFD core, I2C register helpers, platform IRQs, optional DT child node `touch`, and the input core.
- Risks/study notes: probe supports either DT or platform data fallback and directly programs PMIC registers in both paths; pressure is derived from plate resistance and raw measurements, so bogus `res_x` degrades results; threaded IRQ handler reports every conversion synchronously.

## `sources/bpf-next/drivers/input/touchscreen/Kconfig`
- Purpose: large Kconfig menu defining touchscreen driver build options.
- Important symbols/config: top-level `INPUT_TOUCHSCREEN`; this subset visibly includes resistive, USB, serial-serio, PMIC, I2C, SPI, and SoC touchscreen options, with many secondary booleans that specialize composite drivers.
- Dependencies/integration: individual entries express bus/framework dependencies (`I2C`, `SPI_MASTER`, `MFD_*`, `OF`, `GPIOLIB`, `SERIO`, etc.), `select` helper subsystems, and document module names.
- Risks/study notes: this file is the main build/feature surface for touchscreen support; several entries are core/transport split pairs (`*_CORE` plus `*_I2C`/`*_SPI`), and multiple serial touchscreen drivers pull in `SERIO`.

## `sources/bpf-next/drivers/input/touchscreen/Makefile`
- Purpose: maps touchscreen Kconfig symbols to object files and composite module compositions.
- Important symbols/config: composite definitions like `wm97xx-ts-y := wm97xx-core.o`, `goodix_ts-y := goodix.o goodix_fwupload.o`, `tsc2007-y := tsc2007_core.o`; many `obj-$(CONFIG_...) += ...` lines for concrete drivers.
- Dependencies/integration: mirrors `touchscreen/Kconfig`; transport/core split symbols are assembled here into final modules.
- Risks/study notes: build composition matters for modules with internal feature splits (`wm97xx-ts`, `goodix_ts`, `tsc2007`); otherwise this is straightforward build glue.
