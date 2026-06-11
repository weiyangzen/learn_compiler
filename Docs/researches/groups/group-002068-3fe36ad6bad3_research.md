## `sources/bpf-next/drivers/leds/rgb/leds-qcom-lpg.c`
- Purpose: Qualcomm PMIC LPG/PWM/TRILED driver that exposes channels both as LED class devices and as a PWM chip; supports single-color, multicolor, blink, and pattern playback.
- Important symbols/config: `struct lpg`, `lpg_channel`, `lpg_led`, `lpg_data`; register blocks for LPG/TRILED/LUT/SDAM; DT properties `reg`, `color`, `default-state`, `linux,default-trigger`, `qcom,dtest`, `qcom,power-source`, and `nvmem-names`.
- Dependencies/integration: uses `regmap` for PMIC register IO, LED core including multicolor APIs, PWM core, `nvmem` for SDAM-backed pattern engines, and Qualcomm PBS triggers; `lpg_probe()` selects per-PMIC layouts from `lpg_of_table`.
- Risks/study notes: many `regmap_write()`/`nvmem_device_write()` calls in apply paths ignore return values; pattern/LUT management is subtle, especially SDAM vs register LUT backends; `lpg_lut_free()` skips clearing length-1 allocations, which is worth checking against the palindrome/ping-pong shortening path.

## `sources/bpf-next/drivers/leds/simatic/Kconfig`
- Purpose: Kconfig menu for Siemens Simatic IPC LED support, covering one generic driver and three GPIO-backed platform variants.
- Important symbols/config: `LEDS_SIEMENS_SIMATIC_IPC`, `_APOLLOLAKE`, `_F7188X`, `_ELKHARTLAKE`; GPIO variants default to the umbrella symbol.
- Dependencies/integration: all options depend on `SIEMENS_SIMATIC_IPC`; variant drivers additionally require `LEDS_GPIO` plus platform-specific GPIO/pinctrl providers.
- Risks/study notes: defaults make variant modules follow the base option automatically; build-time enablement is strongly platform-coupled, so mismatched pinctrl/GPIO dependencies disable the corresponding LED implementation.

## `sources/bpf-next/drivers/leds/simatic/Makefile`
- Purpose: Builds the Simatic LED drivers according to Kconfig selections.
- Important symbols/config: base driver `simatic-ipc-leds.o`; GPIO variants link `simatic-ipc-leds-gpio-core.o` plus a per-platform wrapper.
- Dependencies/integration: reflects the split between direct I/O-port LEDs and GPIO-backed LEDs.
- Risks/study notes: `simatic-ipc-leds-gpio-core.o` is shared by three platform wrappers, so behavioral bugs there affect all GPIO variants.

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-apollolake.c`
- Purpose: Apollo Lake-specific wrapper that supplies hard-coded GPIO lookup tables for Simatic IPC LEDs.
- Important symbols/config: `simatic_ipc_led_gpio_table` for six LED GPIOs; `simatic_ipc_led_gpio_table_extra` for two extra control lines; probe/remove delegate to generic GPIO core.
- Dependencies/integration: depends on `apollolake-pinctrl.0` GPIO numbering and the common `simatic_ipc_leds_gpio_probe/remove()` helpers.
- Risks/study notes: all GPIO numbers/polarities are platform literals; `table_extra->dev_id` is mutated at runtime, so the design assumes one relevant device instance.

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-core.c`
- Purpose: Common implementation for Simatic GPIO LED variants; creates a synthetic `leds-gpio` platform device with six named status LEDs.
- Important symbols/config: global `simatic_leds_pdev`; `simatic_ipc_gpio_leds[]` naming scheme (`red:`/`green:` status LEDs); exported `simatic_ipc_leds_gpio_probe()` and `_remove()`.
- Dependencies/integration: uses `gpiod_lookup_table` to map board GPIOs into the generic `leds-gpio` driver; checks `simatic_ipc_platform->devmode` before registering.
- Risks/study notes: `simatic_leds_pdev` is global, so this is effectively single-instance; `simatic_ipc_leds_gpio_remove()` unconditionally removes `table_extra`, which callers sometimes pass as `NULL`, making that interface worth auditing.

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-elkhartlake.c`
- Purpose: Elkhart Lake-specific wrapper around the shared GPIO LED core.
- Important symbols/config: one `gpiod_lookup_table` for six LEDs on GPIO controller `INTC1020:04`; no extra control-line table.
- Dependencies/integration: probe/remove just forward to the common core with `table_extra == NULL`.
- Risks/study notes: correctness depends entirely on the hard-coded GPIO mapping; because remove passes `NULL` for the extra table, the core remove helper’s null-handling is a critical detail.

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-f7188x.c`
- Purpose: Nuvoton F7188X-specific wrapper choosing GPIO mappings by Simatic device mode.
- Important symbols/config: `simatic_ipc_led_tables`; separate lookup tables for `SIMATIC_IPC_DEVICE_227G` and `SIMATIC_IPC_DEVICE_BX_59A`; optional extra table only for `227G`.
- Dependencies/integration: fetches platform data with `dev_get_platdata()`, stores selected tables in driver data, then calls the common GPIO probe/remove helpers.
- Risks/study notes: BX-59A has no extra table, so remove again relies on safe handling of `NULL`; platform behavior is entirely table-driven, with no runtime GPIO validation beyond lookup success.

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio.h`
- Purpose: Shared header for the Simatic GPIO LED helpers.
- Important symbols/config: declarations for `simatic_ipc_leds_gpio_probe()` and `_remove()`.
- Dependencies/integration: assumes includers already pulled in `struct platform_device` and `struct gpiod_lookup_table` definitions.
- Risks/study notes: very small surface area; the helper contract is pointer-based and does not document whether `table_extra` may be `NULL`, even though wrappers use both forms.

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds.c`
- Purpose: Direct I/O-port LED driver for older Simatic IPCs with LEDs controlled through port `0x404E`.
- Important symbols/config: `SIMATIC_IPC_LED_PORT_BASE`, `simatic_ipc_leds_io[]` masks/names, `simatic_ipc_led_set_io()`/`_get_io()`, `reg_lock`.
- Dependencies/integration: only supports `SIMATIC_IPC_DEVICE_227D` and `SIMATIC_IPC_DEVICE_427E`; registers plain LED class devices from platform data.
- Risks/study notes: LED bit definitions are active-low; probe mutates the static mask table with `swab16()` for 227D, so repeated probing would re-swap entries unless only one instance ever exists.

## `sources/bpf-next/drivers/leds/trigger/Kconfig`
- Purpose: Kconfig menu for the LED trigger subsystem and the built-in trigger modules.
- Important symbols/config: top-level `LEDS_TRIGGERS` gate plus per-trigger booleans/tristates such as `LEDS_TRIGGER_TIMER`, `NETDEV`, `PATTERN`, `TTY`, `INPUT_EVENTS`.
- Dependencies/integration: several triggers depend on subsystems like `ATA`, `NET`, `TTY`, `INPUT`, `MTD`, `GPIOLIB`; some options are default `y`, others opt-in.
- Risks/study notes: trigger availability is compile-time sliced by subsystem presence; `LEDS_TRIGGER_PATTERN` and hardware pattern-capable LED drivers interact closely but are configured independently.

## `sources/bpf-next/drivers/leds/trigger/Makefile`
- Purpose: Object list for LED trigger modules and built-ins.
- Important symbols/config: one object per trigger source, e.g. `ledtrig-netdev.o`, `ledtrig-pattern.o`, `ledtrig-tty.o`.
- Dependencies/integration: mirrors the Kconfig symbols one-to-one.
- Risks/study notes: mapping is straightforward; failures in shared internal LED APIs affect many independently built trigger objects.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-activity.c`
- Purpose: Software trigger that modulates LED blink rate and duty cycle from instantaneous CPU activity.
- Important symbols/config: `struct activity_data`, `led_activity_function()`, `invert` sysfs attribute, panic/reboot notifiers, trigger name `"activity"`.
- Dependencies/integration: samples `kernel_cpustat`, uses timers and LED software blink state flags from `../leds.h`.
- Risks/study notes: sampling math intentionally scales to fit 32-bit intermediates; sysfs updates and timer state are lightly synchronized, so races are possible but likely tolerable for trigger state.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-backlight.c`
- Purpose: Trigger that mirrors display blank/unblank state onto LEDs.
- Important symbols/config: exported `ledtrig_backlight_blank(bool)`, `struct bl_trig_notifier`, per-LED `inverted` sysfs attribute.
- Dependencies/integration: maintains a global list of LEDs using this trigger; other code calls `ledtrig_backlight_blank()` to broadcast blanking events.
- Risks/study notes: it stores and restores a cached brightness, so brightness changes made while blanked can be overwritten when unblanking.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-camera.c`
- Purpose: Simple camera flash/torch trigger pair.
- Important symbols/config: `DEFINE_LED_TRIGGER(ledtrig_flash/torch)`, exported `ledtrig_flash_ctrl()` and `ledtrig_torch_ctrl()`.
- Dependencies/integration: drivers can call the exported helpers instead of managing LEDs directly; trigger names are `"flash"` and `"torch"`.
- Risks/study notes: intentionally minimal; only supports full-on/full-off events.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-cpu.c`
- Purpose: Trigger family for per-CPU and aggregate CPU activity indication.
- Important symbols/config: per-CPU `struct led_trigger_cpu`, exported `ledtrig_cpu(enum cpu_led_event)`, aggregate trigger `trig_cpu_all`, names `"cpu"` and `"cpu0"`..`"cpu7"`.
- Dependencies/integration: ties into syscore suspend/resume/shutdown and CPU hotplug via `cpuhp_setup_state()`.
- Risks/study notes: only the first eight per-CPU triggers are registered even if `CONFIG_NR_CPUS` is much larger; later CPUs contribute only to the aggregate trigger.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-default-on.c`
- Purpose: Trigger that simply turns an LED on when activated.
- Important symbols/config: `defon_trig_activate()`, trigger name `"default-on"`.
- Dependencies/integration: relies only on the generic LED trigger framework.
- Risks/study notes: no deactivate hook, so any state restoration is left to later trigger changes or LED core behavior.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-disk.c`
- Purpose: Disk-activity trigger set for generic, read-only, and write-only activity.
- Important symbols/config: `ledtrig_disk_activity(bool write)`, `BLINK_DELAY`, triggers `"disk-activity"`, `"disk-read"`, `"disk-write"`.
- Dependencies/integration: storage code can call the exported helper to emit one-shot blinks.
- Risks/study notes: no throttling or aggregation beyond the LED core’s oneshot blink behavior.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-gpio.c`
- Purpose: Trigger that reflects a GPIO input value onto an LED.
- Important symbols/config: `struct gpio_trig_data`, `desired_brightness` sysfs attribute, `gpio_trig_irq()`, trigger name `"gpio"`.
- Dependencies/integration: expects a `trigger-sources` device property resolvable to a GPIO; uses threaded IRQ on both rising and falling edges.
- Risks/study notes: `desired_brightness` is an unconstrained `u8`, so userspace can request values above `max_brightness`; behavior also depends on the underlying GPIO provider exposing a usable IRQ.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-heartbeat.c`
- Purpose: Load-average-based heartbeat pattern trigger.
- Important symbols/config: `struct heartbeat_trig_data`, `led_heartbeat_function()`, `invert` sysfs attribute, panic/reboot notifiers, trigger name `"heartbeat"`.
- Dependencies/integration: uses `avenrun[]` and LED software blink state.
- Risks/study notes: panic behavior forces the LED off instead of continuing a visible panic-specific pattern; as with `activity`, sysfs writes are minimally synchronized with the timer callback.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-input-events.c`
- Purpose: Global trigger that turns LEDs on for a configurable time after keyboard/mouse/touch input activity.
- Important symbols/config: module param `led_off_delay_ms`, global `input_events_data`, delayed work, trigger name `"input-events"`.
- Dependencies/integration: registers an input handler matching `EV_KEY`, `EV_REL`, or `EV_ABS`; all matching input activity feeds one shared trigger.
- Risks/study notes: state is global, not per-LED or per-input-device; every matching event source prolongs the same timeout.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-mtd.c`
- Purpose: MTD/NAND activity trigger pair.
- Important symbols/config: exported `ledtrig_mtd_activity()`, triggers `"mtd"` and `"nand-disk"`.
- Dependencies/integration: MTD code can call the helper to emit oneshot blinks.
- Risks/study notes: same simple oneshot model as `ledtrig-disk`; no richer state.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-netdev.c`
- Purpose: Rich network-device trigger that can reflect link state, duplex, link speed, TX/RX activity, and optionally offload control to LED hardware.
- Important symbols/config: `struct led_netdev_data`; sysfs attributes `device_name`, `interval`, `offloaded`, and mode bits (`link`, `rx`, `tx`, `link_1000`, etc.); helpers `can_hw_control()` and `set_baseline_state()`.
- Dependencies/integration: uses netdevice notifiers, ethtool link settings, delayed work polling of stats, and optional LED hardware-control callbacks.
- Risks/study notes: lock ordering is nontrivial (`rtnl_lock()` before trigger mutex in `set_device_name()`); unsupported hw-offload modes intentionally fall back to software or return `-EOPNOTSUPP` depending on LED capabilities.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-oneshot.c`
- Purpose: Trigger that exposes a sysfs-controlled one-shot pulse.
- Important symbols/config: `struct oneshot_trig_data`, sysfs attrs `delay_on`, `delay_off`, `invert`, `shot`; default delay `100 ms`.
- Dependencies/integration: uses generic LED oneshot blink helpers and optional default LED pattern initialization.
- Risks/study notes: `invert` writes immediately force the LED on/off baseline; default-pattern support only accepts exactly two values.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-panic.c`
- Purpose: Dedicated panic trigger that rebinds `LED_PANIC_INDICATOR` LEDs during kernel panic and hooks `panic_blink`.
- Important symbols/config: global `trigger`, `led_trigger_panic_notifier()`, `led_trigger_set_panic()`.
- Dependencies/integration: reaches into internal LED lists from `../leds.h`; installed from `device_initcall()`.
- Risks/study notes: manipulates trigger lists directly in panic context, assuming that atomic panic semantics make locking unnecessary.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-pattern.c`
- Purpose: General pattern trigger supporting software timer patterns, high-resolution software patterns, and hardware patterns via LED driver callbacks.
- Important symbols/config: `struct pattern_trig_data`, `enum pattern_type`, sysfs attrs `pattern`, `hr_pattern`, `hw_pattern`, `repeat`, `MAX_PATTERNS`.
- Dependencies/integration: software mode uses `timer_list` or `hrtimer`; hardware mode calls `led_cdev->pattern_set()`/`pattern_clear()` when provided by the LED driver.
- Risks/study notes: parsing and runtime state are mutex-protected but complex; hardware-pattern support is sanitized only by checking that `pattern_set` and `pattern_clear` are both present.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-timer.c`
- Purpose: Classic timer-based blink trigger.
- Important symbols/config: sysfs attrs `delay_on` and `delay_off`; default-pattern initialization accepts two values.
- Dependencies/integration: delegates actual blinking to `led_blink_set()`.
- Risks/study notes: no bounds on user-provided delays beyond what LED core/backends tolerate.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-transient.c`
- Purpose: Trigger for temporary state changes lasting a configured duration.
- Important symbols/config: `struct transient_trig_data`, sysfs attrs `activate`, `duration`, `state`, one timer per LED.
- Dependencies/integration: uses a software timer and LED class brightness setters.
- Risks/study notes: restore behavior is binary (`LED_OFF` vs `LED_FULL`) based on transient state, not the LED’s previous brightness, so it can overwrite a prior non-binary steady state.

## `sources/bpf-next/drivers/leds/trigger/ledtrig-tty.c`
- Purpose: Polling trigger that reflects UART/TTY RX, TX, and modem-control activity.
- Important symbols/config: `struct ledtrig_tty_data`, sysfs attrs `ttyname`, `rx`, `tx`, `cts`, `dsr`, `dcd`, `rng`; delayed work interval `50 ms`.
- Dependencies/integration: uses tty lookup/open helpers, modem-status queries, and serial line counters.
- Risks/study notes: fully polling-based, so state changes can lag; sysfs operations synchronize by waiting for worker completion and can time out with `-ETIMEDOUT`.

## `sources/bpf-next/drivers/leds/uleds.c`
- Purpose: Character-device bridge that lets userspace register a virtual LED and receive kernel brightness changes.
- Important symbols/config: `/dev/uleds` misc device, `struct uleds_device`, `uleds_user_dev`, `uleds_write()` for registration, `uleds_read()`/`poll()` for brightness events.
- Dependencies/integration: registers a `led_classdev` dynamically against the misc device’s backing `struct device`.
- Risks/study notes: registration is one-shot per open file; lifetime is manual even though registration uses devm helpers, so this code is worth reading carefully for unregister ordering.

## `sources/bpf-next/drivers/macintosh/Kconfig`
- Purpose: Kconfig menu for Macintosh-specific hardware support, including ADB, PMU/CUDA/SMU, backlight, thermal control, rackmeter LEDs, and the Apple Motion Sensor.
- Important symbols/config: `MACINTOSH_DRIVERS` umbrella plus `ADB*`, `PMAC_*`, `WINDFARM_*`, `PMAC_RACKMETER`, `SENSORS_AMS*`.
- Dependencies/integration: heavily gated by architecture (`PPC`, `MAC`, `X86`) and by subsystem prerequisites like `INPUT`, `I2C`, `BACKLIGHT_CLASS_DEVICE`, `ATA`.
- Risks/study notes: many options select LED or trigger support indirectly; some legacy options are platform- and 32-bit-only.

## `sources/bpf-next/drivers/macintosh/Makefile`
- Purpose: Build map for Macintosh-specific drivers.
- Important symbols/config: composes feature families such as ADB controllers, PMU/SMU support, thermal drivers, rack-meter LEDs, and `ams/`.
- Dependencies/integration: mirrors the Kconfig feature decomposition, with multi-object aggregates for Windfarm variants and AMS.
- Risks/study notes: several features reuse common objects across multiple machine-specific targets, so shared bugs can surface under many configs.

## `sources/bpf-next/drivers/macintosh/adb-iop.c`
- Purpose: ADB controller backend for machines using the IOP-based ISM transport.
- Important symbols/config: global request queue (`current_req`, `last_req`), `adb_iop_state`, `adb_iop_driver`, autopoll state `autopoll_devs`/`autopoll_addr`.
- Dependencies/integration: plugs into the generic ADB core via `struct adb_driver`; relies on IOP messaging/listener APIs and delivers autopoll data with `adb_input()`.
- Risks/study notes: state is global and protected only with interrupt disable sections; synchronous sends busy-poll by repeatedly calling `adb_iop_poll()`.

## `sources/bpf-next/drivers/macintosh/adb.c`
- Purpose: Core Apple Desktop Bus layer: controller selection, bus reset/probe, device-handler registration, input dispatch, PM interactions, and `/dev/adb`.
- Important symbols/config: `adb_driver_list[]`, `adb_controller`, `adb_handler[]`, `adb_reset_bus()`, `adb_request()`, `adb_register()/adb_unregister()`, char device major `56`.
- Dependencies/integration: controller backends implement `struct adb_driver`; clients subscribe via `adb_client_list` notifier or register per-device handlers; PM uses a tiny platform device/driver pair.
- Risks/study notes: concurrency is intricate, using both `adb_handler_mutex` and `adb_handler_lock`; error paths in `adbdev_init()` are partial; `/dev/adb` writes can block on probe/reset semaphore state.

## `sources/bpf-next/drivers/macintosh/adbhid.c`
- Purpose: Input-layer frontend for ADB keyboards, mice, trackpads, and button devices, with many device-specific quirks and initialization sequences.
- Important symbols/config: `adb_to_linux_keycodes[]`, `struct adbhid`, per-device flags for Fn/capslock/power translation, `adbhid_probe()`, mouse init helpers (`init_trackpad()`, `init_microspeed()`, etc.).
- Dependencies/integration: registers handlers with the ADB core, creates `input_dev` instances, optionally talks to PMAC backlight APIs, and manages keyboard LEDs via ADB write requests.
- Risks/study notes: protocol handling is highly ad hoc and device-specific; global LED request queuing and special key translation logic are subtle and worth tracing carefully.

## `sources/bpf-next/drivers/macintosh/ams/Makefile`
- Purpose: Build rules for the Apple Motion Sensor driver family.
- Important symbols/config: `ams-core.o`, `ams-input.o`, optional `ams-pmu.o` and `ams-i2c.o`, linked into `ams.o`.
- Dependencies/integration: PMU and I2C backends are compiled in conditionally under the same module/object.
- Risks/study notes: the resulting driver is a singleton with backend selection done at runtime in `ams-core.c`.

## `sources/bpf-next/drivers/macintosh/ams/ams-core.c`
- Purpose: Shared AMS core providing orientation-adjusted sensor reads, sysfs exposure, interrupt handling, backend attach/detach, and runtime backend discovery.
- Important symbols/config: global `ams_info`, `ams_sensors()`, sysfs `current`, IRQ worker `ams_worker`, `ams_sensor_attach()/detach()`, module param `verbose`.
- Dependencies/integration: uses PMF IRQ clients, OF platform device creation, and delegates raw sensor access to backend callbacks in `ams_info`.
- Risks/study notes: the `orientation` property is assumed to contain two words with no explicit length check; this file enforces the single-sensor model for the whole machine.

## `sources/bpf-next/drivers/macintosh/ams/ams-i2c.c`
- Purpose: I2C backend for Apple Motion Sensor hardware.
- Important symbols/config: AMS register map and commands, `ams_i2c_cmd()`, `ams_i2c_probe()/remove()`, backend callbacks `ams_i2c_get_xyz()`, `ams_i2c_clear_irq()`, `ams_i2c_get_vendor()`.
- Dependencies/integration: installs an `i2c_driver`, fills `ams_info` callback slots, then calls `ams_sensor_attach()` to expose sysfs/input behavior.
- Risks/study notes: several low-level helpers ignore or collapse SMBus errors into generic failure; version checks are hard-coded and can reject unexpected-but-compatible firmware.

## `sources/bpf-next/drivers/macintosh/ams/ams-input.c`
- Purpose: Optional joystick-style input interface for AMS data.
- Important symbols/config: module params `joystick` and `invert`, `ams_idev_poll()`, sysfs `joystick`, calibration fields `xcalib/ycalib/zcalib`.
- Dependencies/integration: polls through the shared `ams_sensors()` path and registers an `input_dev` attached to `ams_info.of_dev`.
- Risks/study notes: enabling input calibrates once at startup and then reports deltas; `ams_input_init()` ignores failures from the initial auto-enable path and still creates the sysfs attribute.

## `sources/bpf-next/drivers/macintosh/ams/ams-pmu.c`
- Purpose: PMU-based backend for Apple Motion Sensor hardware.
- Important symbols/config: PMU register definitions, `ams_pmu_cmd` read from OF `reg`, sync wrappers `ams_pmu_set_register()/get_register()`, IRQ control helpers.
- Dependencies/integration: uses `pmu_request()` over the ADB/PMU path, fills `ams_info` callbacks, and then attaches via `ams_sensor_attach()`.
- Risks/study notes: register accessor helpers use a static `adb_request`, so they rely on serialized task-context use; PMU request failures often degrade to silent zero/default values.

## `sources/bpf-next/drivers/macintosh/ams/ams.h`
- Purpose: Internal interface shared by AMS core, input frontend, and PMU/I2C backends.
- Important symbols/config: `enum ams_irq`, singleton `struct ams`, extern `ams_info`, and backend/input attach function declarations.
- Dependencies/integration: centralizes callback contracts (`get_xyz`, `get_vendor`, `clear_irq`, `exit`) and shared state such as OF device, locks, and calibration.
- Risks/study notes: the lock discipline is documented only in comments; the singleton `ams_info` design forbids multi-device support by construction.
