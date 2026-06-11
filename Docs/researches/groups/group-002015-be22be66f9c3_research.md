## `sources/bpf-next/drivers/input/evdev.c`
- Purpose: implements `/dev/input/event*` character devices that expose raw input events, writes/injection, polling, async notification, and the large evdev ioctl surface.
- Important symbols: `struct evdev`, `struct evdev_client`, per-client ring buffer with `head/tail/packet_head`, filtering via `evmasks`, exclusive access via `evdev_grab()`, timestamp clock selection via `evdev_set_clk_type()`, and main ioctl dispatcher `evdev_do_ioctl()`.
- Dependencies: input core (`input_open_device`, `input_inject_event`, `input_get_timestamp`, keycode/FF helpers), MT helpers, `input-compat.h` for 32-bit user ABI translation, RCU/list locking, `cdev`/`device` infrastructure.
- Integration role: registered as an `input_handler`; `evdev_connect()` allocates a minor and char device, `evdev_events()` fans device events into client queues, and file ops map userspace reads/writes/ioctls onto input core operations.
- Risks/study notes: correctness depends on mixed mutex/spinlock/RCU ordering; overflow intentionally rewrites queue state to inject `SYN_DROPPED`; `EVIOCG*` state reads flush queued events of same type to avoid duplicate state; compat/endian bit packing in `bits_to_user()/bits_from_user()` is ABI-sensitive.

## `sources/bpf-next/drivers/input/ff-core.c`
- Purpose: generic force-feedback core for upload/playback/erase/flush of `struct ff_effect` objects attached to an input device.
- Important symbols: `check_effect_access()`, `check_effects_compatible()`, `compat_effect()` for rumble-to-periodic emulation, exported APIs `input_ff_upload()`, `input_ff_erase()`, `input_ff_flush()`, `input_ff_event()`, `input_ff_create()`, `input_ff_destroy()`.
- Dependencies: `struct ff_device` callbacks (`upload`, `erase`, `playback`, `set_gain`, `set_autocenter`, `destroy`), device/event bitmaps, `dev->event_lock`, per-FF mutex.
- Integration role: called from evdev ioctls and input event dispatch; sets `dev->flush` and `dev->event` handlers for FF-capable devices and manages effect ownership per open file.
- Risks/study notes: ownership is enforced by `file *`; compatible replacement is type-restricted, especially for `FF_PERIODIC`; erase path temporarily clears owner before device callback, then restores on failure; good entry points are `input_ff_create()` and `input_ff_event()`.

## `sources/bpf-next/drivers/input/ff-memless.c`
- Purpose: force-feedback implementation for devices that cannot store effects in hardware, by combining active effects in software and replaying synthesized output.
- Important symbols: `struct ml_device`, `struct ml_effect_state`, timer-driven scheduler (`ml_schedule_timer`, `ml_effect_timer`), envelope math (`apply_envelope`, `calculate_next_time`), combiner (`ml_get_combo_effect`, `ml_combine_effects`), exported `input_ff_create_memless()`.
- Dependencies: built on `ff-core` objects/callbacks, `dev->event_lock`, kernel timer API, fixed-point trig helpers from `fixp-arith.h`.
- Integration role: installs FF callbacks (`upload`, `playback`, `set_gain`, `destroy`) on top of a normal `ff_device`; lets simple drivers provide only a `play_effect()` sink.
- Risks/study notes: heavy statefulness around `FF_EFFECT_STARTED/PLAYING/ABORTING`; timer rescheduling and state mutation happen under spinlock; combo logic groups by “compatible” effect type, so mixed-type behavior is constrained; review `ml_ff_playback()` plus `ml_play_effects()` first.

## `sources/bpf-next/drivers/input/gameport/Kconfig`
- Purpose: Kconfig menu for the generic gameport subsystem and a small set of hardware-specific low-level gameport drivers.
- Important symbols/configuration: `CONFIG_GAMEPORT` gates the subsystem; child configs are `GAMEPORT_NS558`, `GAMEPORT_L4`, `GAMEPORT_EMU10K1`, and `GAMEPORT_FM801` with ISA/PCI/IOPORT dependency guards.
- Dependencies: config options select or depend on bus support (`ISA`, `PCI`, `HAS_IOPORT`) rather than input handlers directly.
- Integration role: controls whether `drivers/input/gameport/Makefile` builds the bus layer and hardware ports that higher-level joystick/gameport protocol drivers consume.
- Risks/study notes: several sound cards provide gameport support elsewhere, as noted in help text; the menu is infrastructure-only, not the joystick protocol drivers in `drivers/input/joystick`.

## `sources/bpf-next/drivers/input/gameport/Makefile`
- Purpose: build wiring for the gameport subsystem.
- Important symbols/configuration: maps `CONFIG_GAMEPORT*` options to `gameport.o`, `emu10k1-gp.o`, `fm801-gp.o`, `lightning.o`, and `ns558.o`.
- Dependencies: driven entirely by Kconfig symbols.
- Integration role: separates the generic bus/core (`gameport.o`) from hardware port providers.
- Risks/study notes: no local logic; useful as the quickest index of which low-level drivers live under this directory.

## `sources/bpf-next/drivers/input/gameport/emu10k1-gp.c`
- Purpose: PCI driver exposing SB Live/Audigy family gameport hardware as a `struct gameport`.
- Important symbols: `struct emu`, PCI ID table `emu_tbl`, lifecycle pair `emu_probe()`/`emu_remove()`.
- Dependencies: PCI core, legacy I/O region reservation, generic gameport allocation/registration APIs.
- Integration role: creates one gameport backed by BAR0 I/O space, names it `"EMU10K1"`, then higher-level gameport protocol drivers can bind to it.
- Risks/study notes: simple driver with no custom read/open callbacks, so it relies on gameport defaults; teardown uses `release_region()` and `pci_disable_device()`, making resource ownership straightforward.

## `sources/bpf-next/drivers/input/gameport/fm801-gp.c`
- Purpose: PCI gameport driver for ForteMedia FM801, with optional cooked joystick reads.
- Important symbols: `struct fm801_gp`, `fm801_gp_cooked_read()`, `fm801_gp_open()`, `fm801_gp_probe()/remove()`, `HAVE_COOKED`.
- Dependencies: PCI core, I/O port access, gameport core APIs, reserved 0x10-byte region.
- Integration role: registers a gameport whose raw access comes from default handlers and whose cooked mode can directly decode four axes and four buttons from FM801 registers.
- Risks/study notes: `fm801_gp_remove()` calls `release_resource()` rather than `release_region()`, so resource-management conventions are worth checking against the rest of the tree; `HAVE_COOKED` is compile-time local, not Kconfig-driven.

## `sources/bpf-next/drivers/input/gameport/gameport.c`
- Purpose: generic gameport bus/core: registration, asynchronous event processing, driver binding, sysfs control, polling, and speed measurement.
- Important symbols: global `gameport_mutex`, `gameport_list`, async queue `gameport_event_list`, port lifecycle helpers (`gameport_init_port`, `gameport_add_port`, `gameport_destroy_port`), bind/rebind/disconnect helpers, exported polling/open/close/registration APIs.
- Dependencies: device core/bus model, workqueues, timers, architecture-specific timing helpers, `CONFIG_HAS_IOPORT` defaults.
- Integration role: hardware drivers register `struct gameport`; protocol drivers register `struct gameport_driver`; this file mediates matching, child ports, sysfs `drvctl`, and periodic poll callbacks.
- Risks/study notes: registration is intentionally asynchronous through `system_long_wq`; duplicate event suppression and pending-child cleanup are subtle; `gameport_bus_match()` only checks `drv->ignore`, so actual probing policy lives in connect logic; study event queueing plus `gameport_disconnect_port()` together.

## `sources/bpf-next/drivers/input/gameport/lightning.c`
- Purpose: ISA driver for the PDPI Lightning 4 gamecard, exposing up to eight logical gameports across primary/secondary cards.
- Important symbols: low-level command constants (`L4_SELECT_*`, `L4_CMD_*`), calibration helpers (`l4_getcal`, `l4_setcal`, `l4_calibrate`), per-port read/open handlers, static `l4_ports[8]`.
- Dependencies: direct port I/O at fixed port `0x201`, gameport core, ISA region reservation.
- Integration role: probes up to two cards in `l4_init()`, creates four logical gameports per card, and registers them with cooked read/calibration support.
- Risks/study notes: probe and command sequencing are timing-sensitive and busy-bit based; module exit restores calibration constants before unregistering; because ports are preallocated in a static array, teardown assumptions are simple but rigid.

## `sources/bpf-next/drivers/input/gameport/ns558.c`
- Purpose: classic IBM/NS558 gameport support over ISA probing and PnP enumeration.
- Important symbols: ISA probe list `ns558_isa_portlist`, `ns558_isa_probe()`, PnP ID table and `ns558_pnp_probe()`, global `ns558_list`.
- Dependencies: I/O port probing, PnP core, gameport registration APIs.
- Integration role: supplies generic gameport ports for legacy hardware, preferring PnP discovery first and then ISA heuristic probing.
- Risks/study notes: ISA detection intentionally pokes hardware and relies on joystick-attached behavior plus mirror detection; resource cleanup differs by ISA/PnP path but is normalized through the shared list; good file to study old-school hardware probing patterns.

## `sources/bpf-next/drivers/input/input-compat.c`
- Purpose: userspace ABI compatibility wrappers for 32-bit input event and force-feedback structures.
- Important symbols: `input_event_from_user()`, `input_event_to_user()`, `input_ff_effect_from_user()`, `input_bits_to_string()`, plus `CONFIG_COMPAT` split paths.
- Dependencies: `input-compat.h` layout definitions, `in_compat_syscall()`, `COMPAT_USE_64BIT_TIME`, `compat_ptr()`, safe copy helpers.
- Integration role: used by evdev and input core proc/sysfs formatting so one kernel can serve both native and compat callers correctly.
- Risks/study notes: structure layout and pointer-field handling are ABI-critical; the FF compat path relies on `custom_data` being the last field in the compat struct.

## `sources/bpf-next/drivers/input/input-compat.h`
- Purpose: declarations and compat structure definitions for 32-bit input ABI handling.
- Important symbols: `struct input_event_compat`, `struct ff_periodic_effect_compat`, `struct ff_effect_compat`, inline `input_event_size()`, function prototypes.
- Dependencies: `linux/compat.h`, `linux/input.h`, compile-time `CONFIG_COMPAT`.
- Integration role: shared header for evdev/input core code that needs to size or translate user-visible structs.
- Risks/study notes: `input_event_size()` changes with compat syscall state and time ABI, so read/write paths must use it consistently rather than `sizeof(struct input_event)`.

## `sources/bpf-next/drivers/input/input-core-private.h`
- Purpose: small private header for input-core-internal entry points.
- Important symbols: forward decl of `struct input_dev`; declarations for `input_mt_release_slots()` and `input_handle_event()`.
- Dependencies: none beyond input core implementation files.
- Integration role: lets helpers like multitouch code call core internals without exporting them to drivers.
- Risks/study notes: explicit comment says these APIs are not for drivers/handlers; useful boundary marker for what is considered internal coupling.

## `sources/bpf-next/drivers/input/input-leds.c`
- Purpose: bridges `EV_LED` capabilities from input devices into LED class devices.
- Important symbols: `input_led_info[]` mapping LED codes to names/triggers, `struct input_led`, `struct input_leds`, brightness get/set callbacks, `input_leds_connect()/disconnect()`.
- Dependencies: LED class framework, input handler registration, optional VT and sound LED triggers via config macros.
- Integration role: registers an input handler matching `EV_LED`, opens the device, creates one LED class device per supported LED bit, and injects `EV_LED` events back when brightness is changed.
- Risks/study notes: handler `event()` is empty because LED state is read directly from device bitmaps; naming allocates per-LED strings with `kasprintf`; cleanup order matters because LED class devices hold references into the wrapper.

## `sources/bpf-next/drivers/input/input-mt.c`
- Purpose: multitouch helper library for slot management, pointer emulation, frame sync, and slot assignment.
- Important symbols: `input_mt_init_slots()`, `input_mt_report_slot_state()`, `input_mt_report_pointer_emulation()`, `input_mt_drop_unused()`, `input_mt_sync_frame()`, `input_mt_assign_slots()`, `input_mt_get_slot_by_key()`.
- Dependencies: `linux/input/mt.h`, input core private helpers, per-device `event_lock`, optional reduced-matrix storage `mt->red`.
- Integration role: shared library used by MT-capable drivers and by input core reset/inhibit paths; manages `dev->mt` state and associated ABS capability setup.
- Risks/study notes: several routines require `event_lock` held or acquire it internally; slot assignment uses reduced-matrix heuristics rather than a named external algorithm; pointer emulation behavior changes with `INPUT_MT_*` flags.

## `sources/bpf-next/drivers/input/input-poller.c`
- Purpose: helper infrastructure for polling-based input devices, including sysfs-configurable poll interval control.
- Important symbols: `struct input_dev_poller`, delayed-work loop (`input_dev_poller_queue_work`, `input_dev_poller_work`), setup/start/stop APIs, sysfs attributes `poll`, `max`, `min`, and `input_poller_attribute_group`.
- Dependencies: workqueues, input device mutex, jiffies conversion, exported setup setters/getters.
- Integration role: attached to `input_dev->poller`; input core starts/stops it on open/close and exposes poll interval via device sysfs.
- Risks/study notes: poll function is run immediately on start before delayed scheduling; sysfs writes cancel and requeue work only when `input_device_enabled()` under `input->mutex`.

## `sources/bpf-next/drivers/input/input-poller.h`
- Purpose: private header for polling helper APIs and sysfs attribute group exposure.
- Important symbols: opaque `struct input_dev_poller`, finalize/start/stop declarations, `input_poller_attribute_group`.
- Dependencies: `linux/sysfs.h`.
- Integration role: included by input core and any code that needs the poller lifecycle but not the struct layout.
- Risks/study notes: intentionally minimal; the actual allocator/setup API lives in `input.c`/`input-poller.c`, not here.

## `sources/bpf-next/drivers/input/input.c`
- Purpose: main Linux input core: device/handler registration, event state machine, open/close/grab, sysfs/procfs/uevent surfaces, autorepeat, inhibit, and character-device class plumbing.
- Important symbols: global lists/mutexes, `input_handle_event()` and disposition logic, `input_pass_values()`, open/close/grab APIs, registration paths for devices/handlers/handles, minor allocator, sysfs/procfs formatting, PM hooks, and helper APIs like `input_set_capability()`, `input_set_timestamp()`, `input_enable_softrepeat()`.
- Dependencies: `input-compat`, poller and MT helpers, device core, RCU, IDA, procfs, PM, `input_class`.
- Integration role: central broker between physical drivers, helper libraries, and handlers like evdev/joydev/leds; almost every other file here calls into it.
- Risks/study notes: event routing combines state filtering, batching, flush-on-`SYN_REPORT`, and handler/device fanout under `event_lock`; registration and teardown have separate mutex and RCU phases; good reading order is `input_event()` -> `input_handle_event()` -> `input_event_dispose()` -> handler registration/open paths.

## `sources/bpf-next/drivers/input/joydev.c`
- Purpose: implements `/dev/input/js*` legacy joystick interface on top of the input core.
- Important symbols: `struct joydev`, `struct joydev_client`, correction logic `joydev_correct()`, event fanout `joydev_event()`, legacy read path `joydev_0x_read()`, ioctl handlers for calibration/maps, blacklist and absolute-mouse filters, `joydev_connect()/disconnect()`.
- Dependencies: input core handler model, char-device plumbing, joystick UAPI structs/ioctls, compat ioctl handling, per-client ring buffers and async notification.
- Integration role: attaches to joystick-like input devices, remaps ABS/BTN capabilities into joystick numbering, exposes startup state and event stream through `js_event`.
- Risks/study notes: device matching deliberately excludes touch devices, accelerometers on composite gamepads, and absolute mice; startup events are synthesized per client; two ABIs coexist (`struct js_event` stream and old `JS_DATA_TYPE` read).

## `sources/bpf-next/drivers/input/joystick/Kconfig`
- Purpose: Kconfig menu for higher-level joystick/gamepad drivers.
- Important symbols/configuration: `INPUT_JOYSTICK` menu root, many protocol/transport-specific drivers, repeated `select GAMEPORT` or `select SERIO/USB/I2C/...`, optional FF/LED subfeatures like `JOYSTICK_XPAD_FF`, `JOYSTICK_PSXPAD_SPI_FF`.
- Dependencies: a wide set of buses/subsystems; some drivers explicitly select `INPUT_FF_MEMLESS` or `INPUT_SPARSEKMAP`.
- Integration role: controls which joystick drivers are built above generic input/gameport infrastructure.
- Risks/study notes: this menu is capability-heavy and mixes legacy gameport, serial, USB, I2C, SPI, platform, and parport devices; useful for mapping driver dependencies before reading code.

## `sources/bpf-next/drivers/input/joystick/Makefile`
- Purpose: build map for joystick drivers.
- Important symbols/configuration: one `obj-$(CONFIG_...) += ...` line per driver or subdirectory, including `iforce/`.
- Dependencies: directly mirrors Kconfig symbols.
- Integration role: fastest inventory of concrete driver source filenames and optional subtrees.
- Risks/study notes: no runtime behavior; helpful when correlating Kconfig options to actual module/object names.

## `sources/bpf-next/drivers/input/joystick/a3d.c`
- Purpose: gameport protocol driver for FP-Gaming Assassin 3D / MadCatz Panther family devices.
- Important symbols: `struct a3d`, packet reader `a3d_read_packet()`, checksum `a3d_csum()`, decoder `a3d_read()`, poll loop `a3d_poll()`, optional secondary cooked ADC gameport, `a3d_connect()/disconnect()`.
- Dependencies: generic gameport bus, input core, polling via `gameport_set_poll_handler()` and `gameport_start_polling()`.
- Integration role: binds to a raw gameport, decodes proprietary serial-like packets into input events, and for non-PXL variants also exports a cooked child gameport representing analog axes/buttons.
- Risks/study notes: packet timing constants and checksum validation are critical; one driver exposes both input events and a child gameport depending on detected mode; good study path is `a3d_connect()` then `a3d_read()` for each mode.

## `sources/bpf-next/drivers/input/joystick/adafruit-seesaw.c`
- Purpose: I2C joystick/gamepad driver for the Adafruit Mini I2C Gamepad using Seesaw firmware.
- Important symbols: register constants, `struct seesaw_gamepad`, `seesaw_register_read/write_*()`, `seesaw_read_data()`, polling callback `seesaw_poll()`, sparse keymap `seesaw_buttons_new`, `seesaw_probe()`.
- Dependencies: I2C core, input polling helper, sparse keymap library, devm-managed input device allocation.
- Integration role: resets/configures the Seesaw device, sets GPIO pull-ups for buttons, reports two analog axes plus six buttons through a polled input device.
- Risks/study notes: no interrupt support yet; button state is active-low and masked explicitly; register I/O assumes successful full-length transfers and does not validate short positive transfer counts; polling interval bounds are exposed through input poller sysfs.
