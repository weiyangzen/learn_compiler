## `sources/bpf-next/drivers/hid/hid-nvidia-shield.c`
- Purpose: HID transport/feature driver for NVIDIA SHIELD “Thunderstrike” controllers; adds controller-specific haptics, LED, battery/charger reporting, sysfs identity attributes, and Android-specific key remaps on top of generic HID input.
- Important symbols/config: `struct shield_device` is the common per-device base; `struct thunderstrike` adds `hostcmd_req_work`, `psy_stats_timer`, haptics/LED state, and `update_flags`. Packed HOSTCMD ABI is explicit in `thunderstrike_hostcmd_{req,resp}_report` and related enums/structs, with `THUNDERSTRIKE_HOSTCMD_REPORT_SIZE == 33`. Optional FF path is gated by `CONFIG_NVIDIA_SHIELD_FF`.
- Dependencies/integration: hooks into HID via `probe`, `remove`, `raw_event`, `input_mapping`; registers `input_dev` for rumble, `led_classdev`, and `power_supply`; exports sysfs attrs `firmware_version`, `hardware_version`, `serial_number`; uses `ida` to generate stable per-controller names like `thunderstrike%d`.
- Risks/study notes: ordering matters around teardown: `shield_remove()` destroys subdevices before `timer_delete_sync()`/`cancel_work_sync()`, so review for work/timer callbacks touching unregistered resources. `thunderstrike_parse_led_payload()` has no default case, so unknown LED values leave cached state unchanged. Battery temp conversion is hard-coded from raw thermistor units; any firmware variation would directly affect userspace-visible readings.

## `sources/bpf-next/drivers/hid/hid-ortek.c`
- Purpose: tiny quirk driver that patches malformed HID report descriptors for several Ortek-derived keyboards/presenters.
- Important symbols/config: `ortek_report_fixup()` rewrites a single `Logical Maximum` byte in two known descriptor layouts; device table covers Ortek PKB-1700/WKB-2000, iHome IMAC-A210S, and Skycable presenter.
- Dependencies/integration: pure HID `report_fixup` driver; no custom input/event handling beyond letting HID core parse the corrected descriptor.
- Risks/study notes: matching is byte-offset based (`rdesc[54]`, `rdesc[52]`), so it is intentionally brittle but narrowly scoped; any descriptor revision outside these exact layouts will bypass fixup.

## `sources/bpf-next/drivers/hid/hid-penmount.c`
- Purpose: PenMount touchscreen input mapper that normalizes the first HID button usage to `BTN_TOUCH`.
- Important symbols/config: `penmount_input_mapping()` maps only button 1 on `HID_UP_BUTTON`; other button usages are rejected with `-1`.
- Dependencies/integration: relies on HID core for parsing and event delivery; only customizes input mapping for the listed PenMount USB device ID.
- Risks/study notes: this intentionally suppresses any additional button usages, so it is only correct if the device should expose a single-touch contact button and nothing else.

## `sources/bpf-next/drivers/hid/hid-petalynx.c`
- Purpose: quirk driver for Petalynx “special” devices, especially the Maxter Remote; fixes a descriptor bug and remaps vendor/consumer usages to Linux keycodes.
- Important symbols/config: `pl_report_fixup()` patches low consumer-page maximum values; `pl_input_mapping()` maps vendor-page color/text keys and consumer-page next/back keys with `hid_map_usage_clear`; `pl_probe()` forces `HID_QUIRK_NOGET`.
- Dependencies/integration: standard HID driver with custom `report_fixup`, `input_mapping`, and `probe`; uses `HID_CONNECT_DEFAULT`.
- Risks/study notes: fixup is again offset-signature based and specific to one descriptor layout. `HID_QUIRK_NOGET` changes core behavior for all matched devices, so this file assumes GET_REPORT is unsafe/unnecessary.

## `sources/bpf-next/drivers/hid/hid-picolcd.h`
- Purpose: shared contract header for the PicoLCD driver family; defines report IDs, core per-device structs, feature flags, and cross-file function prototypes/stubs.
- Important symbols/config: report ID constants encode the device’s control protocol for LCD, EEPROM, flash, reset, version, LEDs, backlight, and bootloader modes. `struct picolcd_data` is the central state carrier; `struct picolcd_pending` models synchronous request/reply exchanges. Large parts are compiled conditionally by `CONFIG_HID_PICOLCD_{FB,LCD,BACKLIGHT,LEDS,CIR}` and `CONFIG_DEBUG_FS`.
- Dependencies/integration: every `hid-picolcd_*.c` file depends on this ABI; the header provides no-op inline fallbacks when optional subsystems are disabled, letting `hid-picolcd_core.c` call all helpers unconditionally.
- Risks/study notes: the debugfs macro redefining `hid_hw_request()` under `CONFIG_DEBUG_FS` is unusual and globally affects call sites including this header; when reading behavior, remember request paths may be wrapped for logging.

## `sources/bpf-next/drivers/hid/hid-picolcd_backlight.c`
- Purpose: PicoLCD backlight class-device support, exposing LCD brightness/power through the backlight subsystem.
- Important symbols/config: `picolcd_set_brightness()` writes `REPORT_BRIGHTNESS` if the report shape is exactly one 8-bit field/count 1; it tracks both `lcd_brightness` and `lcd_power`. `picolcd_blops` wires `update_status` and `get_brightness`.
- Dependencies/integration: depends on `picolcd_out_report()` from core and `struct picolcd_data`; registered from `picolcd_probe_lcd()` and resumed/suspended through exported helper functions.
- Risks/study notes: brightness writes are skipped only when `PICOLCD_FAILED` is set; otherwise they happen under `data->lock`. The code trusts report layout validation at init/resume time, so descriptor drift would fail fast with `-EINVAL`.

## `sources/bpf-next/drivers/hid/hid-picolcd_cir.c`
- Purpose: Consumer IR receiver support for PicoLCD devices using `rc-core` raw IR events.
- Important symbols/config: `picolcd_raw_cir()` decodes report payload into `struct ir_raw_event`, treating 16-bit network-order words with sign-as-pulse semantics and applying a first-interval quirk subtracting 15000us. `picolcd_init_cir()` registers an `RC_DRIVER_IR_RAW` device with `RC_PROTO_BIT_ALL_IR_DECODER`.
- Dependencies/integration: called from core raw-event path for `REPORT_IR_DATA`; uses `data->lock` and `PICOLCD_CIR_SHUN` to gate delivery while closed.
- Risks/study notes: payload parsing uses `raw_data[0]` as length after core strips the report ID, so malformed length fields can truncate/skip samples but are bounded by `size-1`. The timing quirk is protocol-sensitive and deliberately heuristic.

## `sources/bpf-next/drivers/hid/hid-picolcd_core.c`
- Purpose: central PicoLCD driver: device lifecycle, synchronous HID request/reply plumbing, keypad input handling, sysfs mode switching, PM hooks, and orchestration of optional framebuffer/LCD/backlight/LED/CIR/debugfs submodules.
- Important symbols/config: `picolcd_report()` finds reports by ID; `picolcd_send_and_wait()` serializes outbound reports with `data->mutex` and waits on `struct completion`; `picolcd_raw_event()` demuxes keypad, IR, and generic replies; sysfs attrs `operation_mode` and `operation_mode_delay` switch between LCD and bootloader via `REPORT_EXIT_{FLASHER,KEYBOARD}`.
- Dependencies/integration: probe creates `struct picolcd_data`, starts HID, creates sysfs files, then branches to `picolcd_probe_lcd()` or `_bootloader()` which chain into other `hid-picolcd_*` files. PM hooks call backlight/LCD/framebuffer/LED restore helpers.
- Risks/study notes: the pending-reply model stores only one `data->pending` request at a time, so any competing feature-report traffic can race conceptually, though the mutex serializes internal callers. `picolcd_send_and_wait()` returns a possibly incomplete `work` even on timeout/interrupted wait; callers must validate `in_report/raw_size`.

## `sources/bpf-next/drivers/hid/hid-picolcd_debugfs.c`
- Purpose: debugfs and HID-debug support for PicoLCD, including raw EEPROM/flash access, reset controls, and verbose decoding of input/output reports.
- Important symbols/config: files `reset`, `eeprom`, and `flash` are created under `hdev->debug_dir`; EEPROM ops use 20-byte chunks, flash ops enforce 64-byte erase/write granularity and use `addr_sz` inferred from report descriptors. `picolcd_debug_out_report()` / `picolcd_debug_raw_event()` pretty-print protocol traffic.
- Dependencies/integration: enabled only with `CONFIG_DEBUG_FS`; core and header route HID requests through this layer via the debug wrapper macro. Flash writes serialize with `mutex_flash`.
- Risks/study notes: debugfs exposes destructive flash/EEPROM operations directly to privileged users, so this is operationally powerful tooling, not just logging. Read/write protocol validation is mostly echo-based `memcmp()`, which is simple but assumes device replies mirror request headers exactly.

## `sources/bpf-next/drivers/hid/hid-picolcd_fb.c`
- Purpose: framebuffer implementation for the PicoLCD graphics display, including format conversion and deferred tile-based updates over HID reports.
- Important symbols/config: hard-coded display geometry is `256x64`, 1bpp logical framebuffer with optional 8bpp grayscale user mode. `picolcd_fb_send_tile()` emits one tile via `REPORT_LCD_CMD_DATA` plus `REPORT_LCD_DATA`; `picolcd_fb_update_tile()` converts framebuffer memory into device-native vertical-tile bytes. Sysfs attr `fb_update_rate` controls deferred I/O cadence up to `PICOLCDFB_UPDATE_RATE_LIMIT`.
- Dependencies/integration: initialized from core via `picolcd_init_framebuffer()`, linked to optional LCD/backlight class devices, and refreshed/reset from PM and debugfs paths.
- Risks/study notes: `u8 tdata[64]` in `picolcd_fb_update_tile()` is shifted/ORed without visible initialization, so correctness depends on stack contents unless zeroed elsewhere; this is the first code path to scrutinize. Update throttling uses `hid_hw_wait()` when approaching FIFO depth, which protects transport pressure but can stall deferred work.

## `sources/bpf-next/drivers/hid/hid-picolcd_lcd.c`
- Purpose: LCD contrast control for PicoLCD through the kernel LCD class.
- Important symbols/config: `picolcd_set_contrast()` writes `REPORT_CONTRAST`; `picolcd_init_lcd()` validates a single 8-bit field report, registers `lcd_device`, sets `max_contrast = 0xff`, and seeds contrast to `0xe5`.
- Dependencies/integration: created from `picolcd_probe_lcd()`, restored by `picolcd_resume_lcd()`, and coordinated with framebuffer/backlight in core reset/resume flows.
- Risks/study notes: only contrast is modeled here; no power/state semantics beyond what backlight and framebuffer do elsewhere.

## `sources/bpf-next/drivers/hid/hid-picolcd_leds.c`
- Purpose: exposes PicoLCD general-purpose output bits as 8 LED class devices.
- Important symbols/config: `picolcd_leds_set()` writes `REPORT_LED_STATE` with bitpacked `data->led_state`; each LED is named `"<dev>::GPO<n>"`, `max_brightness = 1`, and toggles one bit via `picolcd_led_set_brightness()`.
- Dependencies/integration: initialized by core after framebuffer/backlight/LCD setup; restore path is `picolcd_leds_set()` from reset/resume logic.
- Risks/study notes: LED objects are heap-allocated individually and manually freed on exit/error. Brightness setters immediately emit HID requests, so repeated userspace LED toggling directly drives transport traffic.

## `sources/bpf-next/drivers/hid/hid-pl.c`
- Purpose: force-feedback support for PantherLord/GreenAsia-derived gamepads/adapters.
- Important symbols/config: `plff_init()` inspects HID output report layout to support two known device formats: a single-field variant and a 4-field variant; `hid_plff_play()` scales `FF_RUMBLE` magnitudes into report field values using `plff->maxval` (`0x7f` or `0xff` for JESS2).
- Dependencies/integration: FF code is compiled only with `CONFIG_PANTHERLORD_FF`; probe optionally enables `HID_QUIRK_MULTI_INPUT`, starts HID without generic FF (`~HID_CONNECT_FF`), then installs memless FF handlers per `hid_input`.
- Risks/study notes: device support is based on report-shape heuristics rather than explicit IDs beyond the coarse table, so atypical clones may fail with `-ENODEV`. The driver writes directly into report field backing storage, so field ordering assumptions are ABI-critical.

## `sources/bpf-next/drivers/hid/hid-plantronics.c`
- Purpose: Plantronics headset/telephony HID mapper with duplicate-key suppression.
- Important symbols/config: `struct plt_drv_data` stores decoded device type plus double-key timing state. `plantronics_input_mapping()` distinguishes standard telephony/consumer usages from vendor pages `0xffa0`/`0xffa2`, mapping volume and mic-mute to Linux keys when appropriate. `PLT_DOUBLE_KEY_TIMEOUT` is 5ms.
- Dependencies/integration: uses `usage_table` to limit event callbacks to relevant usages, `probe` computes device type from top-level collections or PID, and `event` suppresses repeated presses seen within the timeout window.
- Risks/study notes: double-key filtering depends on `HZ`; if jiffy resolution is too coarse the feature is disabled. Mapping logic has multiple product-specific branches, especially for DA60 and BT300-family devices, so behavior is tightly tied to descriptor/application-page shape.

## `sources/bpf-next/drivers/hid/hid-playstation.c`
- Purpose: full-featured HID driver for Sony DualShock 4 and DualSense controllers, covering gamepad input, motion sensors, multitouch touchpad, rumble, LEDs/lightbars, battery reporting, headset jack state, and firmware/hardware metadata.
- Important symbols/config: `struct ps_device` is the base abstraction with battery state, MAC identity, version fields, and per-device `parse_report/remove` callbacks. `struct dualsense` and `struct dualshock4` embed transport-specific output workers, calibration data, LED state, and input devices. Large sets of packed input/output/feature report structs define the on-wire ABI; CRC32 validation/signing uses per-report seeds for BT traffic.
- Dependencies/integration: registers multiple `input_dev`s per controller (`gamepad`, `sensors`, `touchpad`, and USB-only `jack` for DualSense), a `power_supply`, sysfs `firmware_version`/`hardware_version`, multicolor or per-channel LEDs, and force feedback. Global `ps_devices_list` plus MAC addresses reject duplicate BT+USB views of the same physical controller; `ida` assigns player IDs used for LED defaults.
- Risks/study notes: this file is transport- and firmware-sensitive. Report parsing, calibration retrieval, and output behavior all branch on USB vs Bluetooth and product variants; malformed clone devices are partly defended by denominator sanity checks and BT CRC verification. The DS4 dongle path has an extra hotplug/calibration state machine and retries feature-report reads because hidraw users can race feature traffic.

## `sources/bpf-next/drivers/hid/hid-primax.c`
- Purpose: fixes keyboards that encode modifier keys in-band among ordinary scancodes instead of in the HID modifier byte.
- Important symbols/config: `px_raw_event()` scans report ID 0 keyboard packets, moves usages `0xE0..0xE7` into `data[0]` modifier bits, zeroes their original positions, then reinjects the adjusted packet with `hid_report_raw_event()`.
- Dependencies/integration: pure raw-event transform layered on generic HID keyboard handling; matched to one Primax keyboard ID.
- Risks/study notes: the transform assumes the standard boot-keyboard style packet layout where `data[0]` is the modifier byte and payload starts after byte 1. Unknown report IDs are logged and passed through.

## `sources/bpf-next/drivers/hid/hid-prodikeys.c`
- Purpose: hybrid HID + ALSA rawmidi driver for the Creative Prodikeys PC-MIDI keyboard, also exposing extra multimedia keys and sysfs controls for MIDI behavior.
- Important symbols/config: `struct pcmidi_snd` ties HID state to ALSA objects, sustain timers, MIDI channel/octave/sustain settings, and extra-key input state. Sysfs attrs `channel`, `sustain`, and `octave` are writable. HID reports `0x01`, `0x03`, `0x04`, and output report `0x06` form the device-specific protocol; `pk_report_fixup()` patches a bad report count in the descriptor.
- Dependencies/integration: USB-only probe allocates `pcmidi_snd`, parses HID, starts transport, initializes ALSA card/rawmidi input, sets up interface-1-only extra keys, and uses timers to delay note-off events for sustain emulation. `PK_QUIRK_NOGET` can reapply `HID_QUIRK_NOGET` after `hid_parse()`.
- Risks/study notes: interface-number checks are pervasive; only interface 1 gets MIDI and extra-key setup. Sustain uses a fixed pool of 32 timers, so more simultaneous sustained note-offs will silently stop at pool exhaustion. Several sysfs show/store helpers use `sprintf`/`strlen(buf)` style older APIs rather than bounded emit helpers.

## `sources/bpf-next/drivers/hid/hid-pxrc.c`
- Purpose: quirk driver for the PhoenixRC 8-axis flight controller whose descriptor/data stream does not match the intended axis layout.
- Important symbols/config: `pxrc_report_fixup()` replaces the entire report descriptor with `pxrc_rdesc_fixed`, defining 8 one-byte axes including `Slider` and `Dial`. `struct pxrc_priv` caches alternating values because the device appears to multiplex one byte between slider and dial on alternating packets.
- Dependencies/integration: probe only allocates private state, parses the fixed descriptor, and starts generic HID input; raw-event path rewrites `data[1]` and `data[7]` before normal processing.
- Risks/study notes: the driver assumes the alternation pattern is strict and continuous; if packets are dropped or the hardware changes cadence, cached slider/dial values could desynchronize from reality.
