# Chunk Research: chunk_84facec9ba45_0001

Source path: `sources/linux/drivers/platform/x86/lenovo/thinkpad_acpi.c`
Line range: 1-9941

## Scope

This chunk covers the first 9941 lines of the ThinkPad ACPI platform driver. It includes the driver-wide data model, ACPI/procfs/sysfs helpers, rfkill infrastructure, firmware version and quirk tables, and most early subdrivers: metadata, hotkey/input, Bluetooth, WWAN, UWB, optional video switching, keyboard backlight, ThinkLight, CMOS commands, generic LEDs, beep, thermal sensors, native brightness/backlight, optional ALSA/EC volume, fan hwmon/control, mute LEDs, and the beginning of battery charge-control support.

The chunk ends at `static DEVICE_ATTR_RW(charge_control_start_threshold);` in the battery wear-control sysfs section. The remaining battery attribute declarations, battery hook registration, battery subdriver init/exit, later sensor/platform-profile/privacy-screen subdrivers, attribute-group aggregation, platform-driver registration, and module init/exit infrastructure are outside this chunk.

## APIs And Entry Points

Driver-wide helpers and infrastructure visible here include:

- `tpacpi_check_quirks()`, `tpacpi_is_lenovo()`, and `tpacpi_is_ibm()`: match `thinkpad_id` vendor/BIOS/EC fields against per-feature quirk tables.
- `acpi_evalf()`: compact ACPI method evaluator using a small format language (`d` integer result/argument, `v` void result, leading `q` for quiet failure).
- `acpi_ec_read()`, `acpi_ec_write()`, and `issue_thinkpad_cmos_command()`: wrap legacy ACPI EC methods, direct EC access, and CMOS command methods.
- `drv_acpi_handle_init()`, `tpacpi_acpi_handle_locate()`, `dispatch_acpi_notify()`, and `setup_acpi_notify()`: locate ACPI handles/devices and wire ACPI notifications to `struct ibm_struct` subdrivers.
- `dispatch_proc_show()`, `dispatch_proc_open()`, and `dispatch_proc_write()`: common `/proc/acpi/ibm/*` read/write dispatch to per-subdriver callbacks.
- PM/shutdown dispatchers call each registered subdriver's `suspend`, `resume`, and `shutdown` hook.
- `parse_strtoul()`, `tpacpi_disable_brightness_delay()`, and deprecated-attribute warning helpers support sysfs/procfs parsers and user-visible warnings.

Feature entry points visible in this chunk include:

- Rfkill core: `tpacpi_new_rfkill()`, `tpacpi_destroy_rfkill()`, rfkill `.set_block`, deprecated per-radio sysfs helpers, and procfs helpers.
- Hotkeys: `hotkey_init()`, `hotkey_notify()`, `hotkey_suspend()`, `hotkey_resume()`, `hotkey_exit()`, `hotkey_read()`, `hotkey_write()`, input-device open/close, sparse-keymap event reporting, optional NVRAM poll thread, adaptive keyboard controls, tablet/radio switch sysfs, wakeup sysfs, and doubletap sysfs.
- Radios: Bluetooth, WWAN, and UWB init/get/set/exit paths backed by HKEY ACPI methods and rfkill.
- Optional video: output-switch status/set/cycle, automatic switching, display expansion, procfs read/write, and exit restoration.
- LEDs/lights: keyboard backlight LED class device, ThinkLight LED class device, CMOS command sysfs/procfs, generic ThinkPad LED class devices, beep procfs, and mute/micmute trigger LEDs.
- Thermal: thermal-mode detection, `thermal_get_sensor()`, `thermal_get_sensors()`, hwmon `temp*_input`, optional labels, and procfs sensor dump.
- Brightness: native backlight class device, EC/NVRAM/UCMS-step setters, ACPI `_BCL` capability detection, suspend/shutdown NVRAM checkpointing, and procfs compatibility writes.
- Volume: optional ALSA card/control registration, EC mute/volume reads/writes, Lenovo software mute mode, NVRAM checkpointing, hotkey notification, suspend/resume/shutdown/exit, and procfs compatibility writes.
- Fan: access-mode detection, fan speed/status reads, level/speed/enable/disable setters, hwmon `pwm1*` and `fan*_input` attributes, watchdog driver attribute, suspend/resume restoration, and procfs command parsing.
- Battery: ACPI charge-threshold/behaviour get/set/probe helpers and first sysfs show/store wrappers for charge threshold and charge behaviour.

## Data Model And Static Configuration

- `struct ibm_struct` is the local subdriver contract: each feature has a name, optional `/proc` read/write callbacks, lifecycle hooks, optional ACPI notify descriptor, and flags recording init/proc/notify state. The actual registration loop is outside this chunk.
- `struct ibm_init_struct` pairs module-parameter text, init callback, default procfs mode, and `ibm_struct` data for later initialization.
- `tp_features` is the central capability/quirk bitmap. This chunk sets flags for hotkey support, masks, wireless switch, tablet mode source, keyboard/ThinkLight support, brightness quirks, WAN/UWB/Bluetooth, fan quirks, battery primary-forcing, adaptive keyboard, keyboard language, and doubletap.
- `thinkpad_id` stores vendor, BIOS/EC model and release, and DMI model strings. It is populated by later probing code outside this range but is consumed by every quirk table in this chunk.
- ACPI handles are declared through `TPACPI_HANDLE()`, including `ecrd`, `ecwr`, `cmos`, `hkey`, video, light, beep, fan, and other feature-specific handles.
- Firmware event constants enumerate HKEY events for hotkeys, wakeups, dock/bay events, lid/tablet/pen, thermal/AC alarms, rfkill, camera shutter, trackpoint doubletap, profile toggles, and adaptive keyboard rows.
- Hotkey state is split among firmware-supported mask (`hotkey_all_mask`), original firmware mask, reserved mask, driver-needed mask, userspace-visible mask, current ACPI mask, and optional NVRAM poll source mask.
- Rfkill state is represented by `struct tpacpi_rfk` objects in `tpacpi_rfkill_switches[]`, one each for Bluetooth, WWAN, and UWB.
- Fan state includes separate status and control access modes, command capabilities, cached desired/resume levels, quirks for non-standard EC addresses, second fan support, watchdog interval, and a delayed work item on `tpacpi_wq`.
- Battery state in `battery_info` stores per-battery start/stop threshold support/current values, available charge behaviours, and whether individual battery addressing is supported.

## Major Control Flow

### ACPI, Procfs, And Lifecycle Dispatch

Initialization code outside this chunk will call each `ibm_init_struct` entry. The visible subdriver init functions typically locate ACPI handles, probe method availability, apply DMI/BIOS/EC quirks through `tpacpi_check_quirks()`, set `tp_features`, and return `0` or `-ENODEV`.

ACPI notifications are installed per subdriver through `setup_acpi_notify()`. Runtime notifications enter `dispatch_acpi_notify()`, which ignores events unless `tpacpi_lifecycle == TPACPI_LIFE_RUNNING`, then calls the subdriver-specific notify function.

`/proc` operations are deliberately generic. `dispatch_proc_write()` copies at most one page from userspace, NUL-terminates it, calls the feature writer, and converts a zero return into the original byte count.

### Rfkill And Wireless Switch Flow

Bluetooth, WWAN, and UWB each provide firmware `get_status` and `set_status` callbacks. `tpacpi_new_rfkill()` allocates an rfkill device, reads the initial software state, queries WLSW through `hotkey_get_wlsw()`, initializes hardware-block state, registers the rfkill device, and stores it in `tpacpi_rfkill_switches[]`.

Writes from rfkill core or deprecated sysfs/procfs paths call the radio's `set_status()`, then immediately call `tpacpi_rfk_update_swstate()` to reflect what firmware actually accepted. WLSW is hardware-blocking and is updated globally by `tpacpi_rfk_check_hwblock_state()` or `tpacpi_send_radiosw_update()`.

### Hotkey And Input Flow

`hotkey_init()` detects the HKEY interface, HKEY version, firmware event masks, optional WLSW radio switch, tablet-mode method (`GMMS` or `MHKG`), camera shutter switch, and adaptive keyboard support. It sets up IBM or Lenovo sparse-keymap tables, reserves events that firmware/userspace should not duplicate by default, enables the HKEY interface with `MHKC`, programs event masks through `MHKM`, and installs input-device open/close callbacks.

Runtime ACPI notify event `0x80` drains `MHKP` until it returns zero. Events are grouped by high nibble:

- `0x1xxx`: hotkey keypresses and adaptive/extended key ranges.
- `0x2xxx`: wakeup reasons such as undock, bay eject, or critical battery.
- `0x3xxx`/`0x4xxx`: bay and dock acknowledgements/events.
- `0x5xxx`: human-interface state events such as tablet mode, lid, pen, brightness.
- `0x6xxx`: thermal alarms, AC changes, keyboard metadata, tablet changes, palm sensor events.
- `0x7xxx`: rfkill switch changes.
- `0x8xxx`: miscellaneous events including trackpoint doubletap.

Known events may generate evdev reports, sysfs notifications, rfkill state updates, thermal sensor dumps, or internal driver events. Unknown or intentionally forwarded events may generate ACPI netlink events for userspace.

When `CONFIG_THINKPAD_ACPI_HOTKEY_POLL` is enabled, NVRAM-backed events are polled by `hotkey_kthread()`. Configuration changes are coordinated with `hotkey_thread_data_mutex` and `hotkey_config_change`; userspace and driver masks decide which detected NVRAM deltas become input events.

### Lights, LEDs, CMOS, And Beep

Keyboard backlight uses HKEY `MLCG`/`MLCS`, registers `tpacpi::kbd_backlight`, and adds the keyboard-light hotkey to the driver mask. ThinkLight uses either CMOS commands or legacy `LGHT`, optionally reads status through `KBLT`, and registers `tpacpi::thinklight`.

The CMOS subdriver exposes raw CMOS command execution after validating command range `0..21`. The generic LED subdriver detects old/new ACPI or EC LED command modes, restricts unsafe LEDs unless configured otherwise, registers named LED class devices, and translates off/on/blink to legacy command encodings. Beep writes validate command range `0..17` and call `BEEP`, with a two-argument quirk for early models.

Mute and micmute LEDs are independent LED class devices named `platform::mute` and `platform::micmute` with default audio triggers. They call HKEY methods `SSMS` and `MMTS` and cache state for resume.

### Thermal And Brightness Flow

Thermal mode detection prefers EC thermal registers when EC model data exists. It handles standard 8/16-sensor EC layouts, non-standard 12-sensor EC layouts, ACPI `TMP0..TMP7`, and ACPI `UPDT`-refresh mode. HWMON attributes are conditionally visible based on selected mode; EC revision >= 3 also exposes CPU/GPU labels.

Brightness detection first evaluates ACPI video `_BCL` to infer brightness levels and to switch Lenovo Vista-era BIOSes into ACPI brightness mode. Native backlight registration is skipped if standard ACPI backlight is active unless module parameters force it. Supported native modes write either EC `HBRV` or repeated UCMS/CMOS step commands, with EC/NVRAM checkpointing on suspend, shutdown, and exit.

### Volume Flow

When ALSA support is enabled and the `alsa_enable` module parameter permits it, `volume_init()` decides whether EC volume+mute or mute-only is supported from quirks/module parameters. On Lenovo systems it first attempts software mute mode through `HAUM`/`SAUM`, which disables EC mute-button latching and unmutes the hardware gate. If software mute is unavailable or not requested, it registers a small ALSA card with read-only or read/write controls depending on `volume_control_allowed`.

EC writes are serialized by `volume_mutex` because EC register `0x30` and NVRAM mixer byte require read-modify-write. On suspend/shutdown/exit, EC state is checkpointed to NVRAM when using ECNVRAM mode and not in software mute mode.

### Fan Flow

`fan_init()` selects status and control access modes from ACPI method presence, EC probing, and quirks. Status can come from `GFAN`, `FANG`, standard EC registers, or non-standard EC registers. Control can use `SFAN`, `FANW`, `FANS`, or EC `HFSP`, but is disabled unless `fan_control_allowed` is set.

Fan reads report current status/level and tachometer speed. Writes can set level, auto, disengaged/full-speed, enable, disable, speed, or watchdog timeout if the detected command capabilities allow them. HWMON exposes `pwm1_enable`, `pwm1`, `fan1_input`, and optionally `fan2_input`; the driver exposes `fan_watchdog`.

The watchdog delayed work re-enables fan control if userspace leaves manual control active too long. Suspend caches the fan level, and resume only restores states that do not reduce cooling.

### Battery Flow

Battery support starts by defining HKEY battery methods for charge start/stop thresholds, force discharge, and inhibit charge. `tpacpi_battery_acpi_eval()` treats bit 31 of method results as a firmware error. `tpacpi_battery_probe()` checks method availability/support bits, detects individual battery addressing, fills per-battery threshold values and charge behaviour bits, and records `AUTO` as always available.

Visible sysfs helpers map power-supply device names to `BAT_PRIMARY`/`BAT_SECONDARY`, enforce start threshold `[0,99]`, stop threshold `[1,100]`, and start <= stop. Stop value `100` is translated to firmware value `0`. Charge behaviour writes parse the generic power-supply behaviour string and validate firmware state after toggling force-discharge or inhibit-charge.

## State Mutated In This Chunk

- Global lifecycle and handles: `tpacpi_lifecycle`, `root_handle`, `ec_handle`, feature ACPI handles, and the global subdriver list are read or prepared for later infrastructure.
- Global devices: `tpacpi_pdev`, `tpacpi_sensors_pdev`, `tpacpi_hwmon`, `tpacpi_pprof`, `tpacpi_inputdev`, and `tpacpi_inputdev_send_mutex` are referenced throughout this chunk.
- Feature flags: `tp_features` and `tp_warned` are updated by probing, warnings, and runtime control paths.
- Firmware identity: `thinkpad_id` is read by every quirk table in this chunk.
- Rfkill objects: `tpacpi_rfkill_switches[]` is populated/destroyed, and rfkill software/hardware block states are updated from firmware and WLSW.
- Hotkey masks/state: firmware/user/source/driver masks, wakeup reason, autosleep ack, adaptive keyboard saved mode, doubletap enable flag, optional poll thread and poll config are mutated.
- Input state: sparse keymap events and switch states for rfkill, tablet mode, and camera lens cover are reported under `tpacpi_inputdev_send_mutex`.
- LED/backlight/audio/fan class-device state: LED caches, keyboard backlight brightness, ThinkLight state, backlight device brightness, ALSA card/control private data, fan desired/resume levels, fan watchdog interval, and mute LED cached states are changed.
- EC/NVRAM state: many paths write EC registers, CMOS commands, or NVRAM mirror bytes for brightness, volume, and fan control.
- Battery state: `battery_info` records threshold support/current values, charge behaviour bitmasks, and individual-addressing support.

## Dependencies

This chunk depends on:

- Linux ACPI APIs: `acpi_evaluate_object()`, `acpi_get_handle()`, `acpi_get_devices()`, `acpi_install_notify_handler()`, ACPI battery/video helpers, and ACPI netlink event generation.
- EC/NVRAM APIs: `ec_read()`, `ec_write()`, `nvram_read_byte()`, and `nvram_write_byte()`.
- Kernel device frameworks: platform devices/drivers, sysfs attributes, procfs, hwmon, backlight, input/sparse-keymap, LED class, rfkill, power_supply battery hooks/charge behaviour helpers, ALSA control/card APIs, and PM callbacks.
- Synchronization/work primitives: mutexes, lockdep assertions, kthreads, freezer-aware thread stop, delayed work, workqueues, and lifecycle flags.
- Local/adjacent code outside this chunk: subdriver registration loops, platform-driver probe, attribute-group assembly, ThinkPad model probing, `tpacpi_driver_event()`, `palmsensor_refresh()`, later battery hook code, and later DYTC/proximity/profile/privacy-screen implementations.
- Build-time configuration: `CONFIG_THINKPAD_ACPI_DEBUG`, `CONFIG_THINKPAD_ACPI_DEBUGFACILITIES`, `CONFIG_THINKPAD_ACPI_HOTKEY_POLL`, `CONFIG_THINKPAD_ACPI_VIDEO`, `CONFIG_THINKPAD_ACPI_UNSAFE_LEDS`, and `CONFIG_THINKPAD_ACPI_ALSA_SUPPORT` materially change available code and ABI.

## Risks And Edge Cases

- `acpi_evalf()` returns boolean success rather than errno, so callers must consistently translate failures. It supports only integer inputs and integer/void outputs, and misuse of the compact format string is caught only at runtime.
- Many feature probes rely on firmware quirks and partial method availability. A method that exists but has side effects or broken return bits can cause a subdriver to register with unsafe assumptions.
- Deprecated procfs/sysfs compatibility paths still permit direct firmware/EC manipulation. Several writes are gated by `CAP_SYS_ADMIN`, module parameters, or feature flags, but legacy ABI behavior constrains stronger validation.
- Hotkey mask handling is subtle: firmware masks, NVRAM polling masks, userspace masks, and driver-required masks must stay synchronized. Incorrect changes can drop required events or duplicate brightness/volume events already handled by ACPI/input firmware.
- The optional hotkey poller depends on NVRAM edge detection and cannot reconstruct multiple keypresses between polls, especially for volume/mute and brightness.
- `hotkey_notify()` drains firmware events in a loop. Broken firmware that never returns zero could keep the notify path busy.
- Rfkill state has three sources: per-radio firmware state, WLSW hardware block, and rfkill core state. The code intentionally refreshes software state after writes, but racing WLSW changes can still make a userspace write appear ineffective.
- Video output switching is marked dangerous enough that even reads require `CAP_SYS_ADMIN`; old firmware methods may interact badly with graphics drivers.
- EC brightness and volume modes rely on model quirks. The code refuses unknown brightness firmware and Lenovo EC brightness writes, but forced module parameters can still expose fragile paths.
- Volume software mute changes EC mute-button mode and must be restored on exit. Failure to restore `SAUM` is only warned.
- Fan control is intentionally disabled by default. When enabled, wrong access-mode detection or unsupported EC semantics can affect thermal safety; the code adds safeguards such as minimum levels for auto/full-speed and resume never decreasing fan speed.
- Non-standard fan and thermal EC register support is quirk-driven. Missing quirks can hide sensors/fans; wrong quirks can read unrelated EC bytes.
- `mute_led_exit()` unregisters every mute LED class device and then calls `tpacpi_led_set()` for each index, even when init marked an LED unsupported. The cached negative state avoids firmware writes, but unregistering not-registered classdevs depends on init/exit sequencing outside this chunk.
- Battery threshold stores update cached stop threshold before the firmware set succeeds in the stop-threshold path. A failed firmware write returns an error but may leave `battery_info.batteries[battery].charge_stop` inconsistent until reprobe/readback.
- Battery charge-behaviour switching uses `min(ret, ...)` to combine results. This preserves negative errors but can obscure which of two firmware writes failed.

## Unresolved Cross-Chunk References

- The chunk boundary cuts the battery sysfs declarations after only `charge_control_start_threshold`. `charge_control_end_threshold`, `charge_behaviour`, compatibility attribute aliases, battery attribute groups, battery hook add/remove callbacks, battery quirks, and battery subdriver init/exit are outside this range.
- `tpacpi_driver_event()` is forward-declared and called by hotkey thermal/DYTC events, but its implementation is later in the file.
- `palmsensor_refresh()` is forward-declared and called from HKEY palm events; the proximity/DYTC sensor implementation is outside this chunk.
- The actual population of `thinkpad_id`, DMI probing, module parameters, `ibms_init[]`, `ibm_init()`, `ibm_exit()`, platform-driver probe, global attribute groups, module init/exit, and cleanup ordering are outside this chunk.
- Later subdrivers visible in the function index but outside the requested range include LCD PrivacyGuard, proximity sensors, DYTC platform profile, keyboard language, DPRC WWAN antenna type, auxmac, and HWDD.
- Attribute groups referenced by class/platform device registration are partly defined later; exact visibility and registration order must be confirmed in the final file report or adjacent chunk.
