## `sources/bpf-next/drivers/macintosh/ans-lcd.c`
Purpose: misc `/dev/anslcd` driver for Apple Network Server LCD hardware, doing direct MMIO writes to fixed registers at `0xf301c000`.

Important symbols/configuration: `ANSLCD_ADDR`, `ANSLCD_CTRL_IX`, `ANSLCD_DATA_IX`; tunable delays `anslcd_short_delay`/`anslcd_long_delay`; `anslcd_fops`; ioctls handled in `anslcd_ioctl()`; boot banner `anslcd_logo`; OF gate in `anslcd_init()` requires an `lcd` node whose parent is named `gc`.

Dependencies: miscdevice core, OF lookup, raw MMIO (`ioremap`, `out_8`), userspace access helpers, and ioctl constants from `ans-lcd.h`.

Integration role: exposes LCD writes through `.write` and control commands through `.unlocked_ioctl`; init programs the controller and prints a fixed welcome banner; teardown deregisters and unmaps.

Risks: hard-coded MMIO address rather than DT resource lookup; `__get_user()` return values are ignored in both write and ioctl paths; `ANSLCD_SENDCTRL` relies on NUL-terminated userspace data and comments admit protocol ugliness; no `ioremap()` NULL check before use.

Study notes: command bytes `1/2/3` get long delays, all others short; `ANSLCD_CLEAR` replays a full LCD init sequence, not just clear; file offset advances with each write and is used only as a loop counter.

## `sources/bpf-next/drivers/macintosh/ans-lcd.h`
Purpose: tiny ioctl command definition header shared by the ANS LCD driver.

Important symbols/configuration: `ANSLCD_CLEAR`, `ANSLCD_SENDCTRL`, `ANSLCD_SETSHORTDELAY`, `ANSLCD_SETLONGDELAY`.

Dependencies: none beyond inclusion from the driver.

Integration role: defines the userspace ABI expected by `anslcd_ioctl()`.

Risks: values are plain small integers, not `_IO*()`-encoded ioctl numbers, so ABI typing/size checking is absent.

Study notes: delay-setting ioctls are privileged in the implementation, but that policy lives in `ans-lcd.c`.

## `sources/bpf-next/drivers/macintosh/apm_emu.c`
Purpose: installs an APM emulation power-status provider backed by PMU battery state.

Important symbols/configuration: thresholds `APM_CRITICAL` and `APM_LOW`; `pmu_apm_get_power_status()` computes aggregate battery percent, time, charging state, and AC state from globals like `pmu_battery_count`, `pmu_batteries[]`, and `pmu_power_flags`.

Dependencies: `linux/apm-emulation.h`, ADB/PMU interfaces.

Integration role: module init assigns global hook `apm_get_power_status`; exit clears it if still owned by this module.

Risks: relies entirely on mutable PMU globals without locking here; percentage/time math mixes battery types and uses different formulas for smart vs non-smart batteries; negative amperage convention is assumed.

Study notes: if no batteries are present it forces `APM_AC_ONLINE`; `time_units` are minutes; charge percentage is averaged across present batteries, not capacity-weighted beyond per-pack normalization.

## `sources/bpf-next/drivers/macintosh/mac_hid.c`
Purpose: key-to-mouse-button emulation for Macintosh systems, exposing sysctl controls under `/proc/sys/dev/mac_hid`.

Important symbols/configuration: global knobs `mouse_emulate_buttons`, `mouse_button2_keycode`, `mouse_button3_keycode`; emulated input device `mac_hid_emumouse_dev`; handler/filter pair `mac_hid_emumouse_handler` / `mac_hid_emumouse_filter`; sysctl toggle handler `mac_hid_toggle_emumouse()`.

Dependencies: input subsystem, sysctl/procfs, slab allocation, keycode constants.

Integration role: when enabled, registers a synthetic mouse device plus an input handler that intercepts chosen key events from all other EV_KEY devices and re-emits `BTN_MIDDLE`/`BTN_RIGHT`.

Risks: global handler affects every matching key device; keycode sysctls are unchecked beyond integer parsing; dynamic enable/disable is serialized, but key remapping changes while active are not specially coordinated.

Study notes: `connect()` explicitly avoids binding to the synthetic device itself; the filter returns `true` for consumed key events, so matching keystrokes are suppressed from downstream handlers.

## `sources/bpf-next/drivers/macintosh/macio-adb.c`
Purpose: unified ADB controller driver for the Mac I/O / Hydra ASIC.

Important symbols/configuration: register layout `struct adb_regs`; bit definitions for `intr`, `dcount`, `error`, `ctrl`, `autopoll`; global request queue `current_req`/`last_req`; exported `struct adb_driver macio_adb_driver`.

Dependencies: OF node/resource/IRQ lookup, MMIO, ADB core callback `adb_input()`, IRQ handling, spinlocks.

Integration role: probes compatible node `"chrp,adb0"`, maps registers, enables autopoll and IRQs, then services queued `adb_request`s and unsolicited autopoll data through the unified ADB framework.

Risks: sync requests busy-poll with `while (!req->complete) macio_adb_poll()`; no explicit teardown path shown for IRQ or mapping; reply/autopoll buffers are stack-local and size-limited; no validation that `req->nbytes` fits hardware data registers.

Study notes: requests must start with `ADB_PACKET`; the driver strips that byte before sending; TAG interrupt drives transmit, DFB handles command replies or autopoll packets depending on `current_req->sent`.

## `sources/bpf-next/drivers/macintosh/macio_asic.c`
Purpose: core MacIO bus implementation, device enumeration from Open Firmware, and driver/resource management for devices inside Apple MacIO ASICs.

Important symbols/configuration: `macio_bus_type`; `macio_register_driver()` / `macio_unregister_driver()`; resource quirk fixer `macio_resource_quirks()`; enumerator `macio_pci_add_devices()` and per-node builder `macio_add_one_device()`; devres support via `macio_enable_devres()`.

Dependencies: driver core, OF platform/device/resource APIs, PCI integration, IRQ mapping, MacIO arch structures from `asm/macio.h`.

Integration role: registers a custom bus, enumerates OF child nodes under detected MacIO PCI chips, synthesizes `macio_dev` objects, exposes sysfs groups, and provides MMIO reservation helpers for child drivers such as media bay and rack meter.

Risks: many machine-specific resource/IRQ quirks are hardcoded by node name/type; `macio_create_fixup_irq()` appears to populate a resource only when `irq_create_mapping()` returns zero, which looks suspicious; device hot-remove is explicitly unsupported; ordering hack via `macio_on_hold` handles dual-ASIC machines.

Study notes: device names encode bus index, register base, and OF node name; media-bay and ESCC children are recursively added; DMA archdata is copied from the parent PCI device when available.

## `sources/bpf-next/drivers/macintosh/macio_sysfs.c`
Purpose: sysfs attribute group for MacIO devices.

Important symbols/configuration: read-only attributes `name`, `type`, `compatible`, `modalias`, `devspec`; exported `macio_dev_groups[]`.

Dependencies: OF property helpers, platform/macIO device wrappers, device attribute APIs.

Integration role: attached as `dev_groups` on `macio_bus_type`, giving every MacIO device standard OF-derived identity attributes.

Risks: `compatible_show()` increments `buf` by cumulative `length`, which is unusual and worth verifying for correct pointer arithmetic; `type_show()` prints `of_node_get_device_type(dev->of_node)` without null guarding visible here.

Study notes: `modalias_show()` delegates to `of_device_modalias()`, so uevent and sysfs modalias are consistent.

## `sources/bpf-next/drivers/macintosh/mediabay.c`
Purpose: polling-based media-bay hotplug/power/reset state machine for specific PowerBook families.

Important symbols/configuration: `struct mb_ops` abstracts chipset differences; `struct media_bay_info` stores per-bay state; timing constants `MB_POLL_DELAY`, `MB_STABLE_DELAY`, `MB_POWER_DELAY`, `MB_RESET_DELAY`, `MB_SETUP_DELAY`, `MB_IDE_WAIT`; states `mb_empty`..`mb_powering_down`; exported helpers `check_media_bay()`, `lock_media_bay()`, `unlock_media_bay()`.

Dependencies: MacIO bus/driver model, chipset register definitions (`ohare`, `heathrow`, `keylargo`), kernel thread polling, PM hooks, device iteration for hotplug notifications.

Integration role: a `macio_driver` binds to `"media-bay"` nodes, maps control registers, polls insertion/removal, powers devices up/down, toggles resets, and notifies child MacIO drivers via `mediabay_event`.

Risks: global fixed-size `media_bays[MAX_BAYS]` and `media_bay_count++` assume at most two bays; thread handle from `kthread_run()` is discarded and never stopped; all hotplug is polling because interrupt behavior is unreliable; register mapping aligns resource down manually instead of using exact resource.

Study notes: unsupported device type transitions are forced through `MB_NO` to guarantee reset; IDE devices get an extra reset stage; suspend/resume revalidates bay content before restoring power.

## `sources/bpf-next/drivers/macintosh/rack-meter.c`
Purpose: Xserve G5 front-panel CPU “VU meter” driver using I2S plus DBDMA to stream LED patterns.

Important symbols/configuration: `SAMPLE_COUNT`, `CPU_SAMPLING_RATE`; DMA layout `struct rackmeter_dma`; per-CPU sampling state `struct rackmeter_cpu`; main object `struct rackmeter`; `rackmeter_calc_sample()` converts 16 LED bytes into a serial sample word.

Dependencies: MacIO bus, DMA coherent allocation, DBDMA engine, I2S register programming, CPU usage accounting (`kernel_cpustat`), delayed work on CPU 0/1.

Integration role: MacIO driver bound to `i2s`; finds child `i2s-a` plus `lightshow` or virtual sound node, maps I2S/DMA resources, programs a looping DBDMA command ring, and periodically updates LED buffers based on CPU idle deltas.

Risks: explicitly assumes only CPUs 0 and 1 matter; no CPU hotplug handling; several `#if 0` blocks show incomplete integration with generic MacIO resources; IRQ “mark” protocol tolerates only limited stale interrupts before resetting DMA.

Study notes: DMA alternates between `buf1` and `buf2`, with STORE_WORD commands writing mark `1` or `2`; when both CPU bars are dark the driver pauses DMA to save work.

## `sources/bpf-next/drivers/macintosh/smu.c`
Purpose: main SMU driver for PowerMac G5 systems, including command queueing, RTC, SMU-backed I2C, SDB partition extraction, sysfs platform exposure, and `/dev/smu`.

Important symbols/configuration: `struct smu_device`; low-level buffer `struct smu_cmd_buf`; global `smu`; command queue APIs `smu_queue_cmd()`, `smu_queue_simple()`, `smu_poll()`, `smu_spinwait_cmd()`; RTC helpers; I2C path `smu_queue_i2c()` and retry timer; partition reader `smu_get_sdb_partition()`; userland state `struct smu_private`.

Dependencies: OF/platform device APIs, low-memory allocation via `memblock`, GPIO feature calls, IRQs, cache flush helpers, miscdevice, timers, completions, list management.

Integration role: initializes very early from OF type `"smu"`, allocates a sub-2GB command buffer, drives the SMU doorbell protocol, later binds a platform driver for child exposure, and exposes userland access plus internal services to other kernel code.

Risks: several hard-coded hardware assumptions (`0x8000860c` doorbell buffer, GPIO base adjustments); `spinwait` parameter to RTC helpers is unused; some queue/list logic in I2C completion path is intricate and worth close audit; `/dev/smu` events mode is stubbed out.

Study notes: command completion validates ack by expecting bitwise-not of the original command byte; broken-NAP workaround temporarily forces `powersave_nap = 0`; partition data are materialized into OF properties named `sdb-partition-XX`.

## `sources/bpf-next/drivers/macintosh/therm_adt746x.c`
Purpose: thermostat/fan controller driver for ADT7460/ADT7467 devices on iBook G4 / Aluminum PowerBook G4.

Important symbols/configuration: sensor/fan register arrays (`TEMP_REG`, `LIMIT_REG`, `MANUAL_MODE`, `FAN_SPEED`, `FAN_SPD_SET`); module params `limit_adjust`, `fan_speed`, `verbose`; per-device `struct thermostat`; monitor thread `monitor_task()`; sysfs compatibility attributes created on a synthetic `"temperatures"` platform device.

Dependencies: I2C client API, OF properties such as `hwsensor-params-version` and `hwsensor-location`, kernel thread/freezer, platform device creation for ABI compatibility.

Integration role: I2C driver initializes chip mode and thermal limits, optionally forces manual fan control, spawns a 2-second monitoring thread, and exports temperature/fan-limit interfaces via legacy-style sysfs files.

Risks: many I2C helpers ignore partial-success corner cases beyond basic checks; global module params affect all devices; no locking around thread vs sysfs accesses to chip state; uses deprecated-style APIs like `simple_strtol` and manual `DEVICE_ATTR` permissions.

Study notes: in manual mode it computes a step ladder from `fan_speed` to `255` over seven levels; ADT7467 only controls one fan path; driver stores original overtemp limits and restores them on removal.

## `sources/bpf-next/drivers/macintosh/therm_windtunnel.c`
Purpose: thermal controller for the G4 “windtunnel” using a DS1775 thermostat plus ADM1030 fan controller.

Important symbols/configuration: global singleton state `x`; empirical `fan_table[]`; control loop `control_loop()`; probe helpers `attach_fan()` and `attach_thermostat()`; OF platform driver `therm_of_driver`.

Dependencies: I2C, OF platform device creation, kernel thread, PowerMac model checks, direct chip register read/write helpers.

Integration role: on matching thermal design (`thermal-info.id == 3` and `PowerMac3,6`), creates a `"temperature"` platform device, scans I2C buses for the needed chips, then runs a periodic thread that tunes one fan based on CPU temperature thresholds and hysteresis.

Risks: singleton global design, no per-device isolation; chip discovery scans buses by address and adapter name heuristic (`"uni-n"`); thread lifecycle is tied to client removal order; comments note tuning is empirical and validated on one model.

Study notes: sysfs exports only CPU and case temperature; hardware setup lowers DS1775 THERM thresholds from default 80C to 75C/70C when applicable; fan setting printed as `11 - fan_setting`.

## `sources/bpf-next/drivers/macintosh/via-cuda.c`
Purpose: low-level Cuda/Egret system-controller driver handling ADB, RTC/time services, and the byte-level VIA handshake protocol.

Important symbols/configuration: VIA register offsets and handshake bits `TREQ`, `TACK`, `TIP`; Egret timing constants; global state machine `enum cuda_state`; request queue `current_req`/`last_req`; ADB driver `via_cuda_driver`; RTC helpers `cuda_get_time()` / `cuda_set_rtc_time()`.

Dependencies: OF or classic Mac VIA discovery, IRQ handling, ADB core, PMAC feature helpers on PPC, RTC conversion helpers.

Integration role: finds and initializes the VIA-attached controller, syncs the bus, enables autopoll, services ADB requests/replies and unsolicited packets, and exposes CUDA time services.

Risks: complex state machine with platform-specific Egret/Cuda polarity and timing differences; queue and reply buffers are small fixed arrays; request IRQ uses handler pointer as `dev_id`; many recovery paths are protocol-timing sensitive.

Study notes: `find_via_cuda()` performs early hardware sync and enables autopoll before `device_initcall(via_cuda_start)` requests IRQs; ADB replies are post-processed to strip CUDA framing and convert “no response” semantics.

## `sources/bpf-next/drivers/macintosh/via-macii.c`
Purpose: unified ADB driver for Mac II-style VIA-based ADB hardware.

Important symbols/configuration: VIA state bits `ST_CMD`, `ST_EVEN`, `ST_ODD`, `ST_IDLE`; ADB command masks; state machine `enum macii_state`; autopoll bookkeeping `autopoll_devs`, `last_talk_cmd`, `last_poll_cmd`, `srq_asserted`, `bus_timeout`.

Dependencies: classic Mac VIA APIs, IRQs, ADB core.

Integration role: initializes VIA shift-register mode, sends command/reply transactions, performs Talk Register 0 autopolling, and forwards autopoll packets via `adb_input()`.

Risks: heavily timing/protocol dependent; uses a static embedded request for autopoll injection; assumptions about device SRQ behavior are documented as imperfect; reply buffer limited to 16 bytes.

Study notes: unlike CUDA/PMU drivers, autopoll is synthesized by prepending a Talk R0 request into the queue; transceiver state is driven by toggling Port B `ST_*` bits after each byte.

## `sources/bpf-next/drivers/macintosh/via-pmu-backlight.c`
Purpose: PMU-backed backlight implementation using the Linux backlight class.

Important symbols/configuration: brightness curve `bl_curve[FB_BACKLIGHT_LEVELS]`; helpers `pmu_backlight_init_curve()`, `pmu_backlight_curve_lookup()`, `pmu_backlight_get_level_brightness()`; sleep gate `sleeping`; PM callback `pmu_backlight_set_sleep()`.

Dependencies: PMU request API, backlight core, PowerMac backlight helpers, OF machine compatibility checks.

Integration role: registers a platform backlight device `"pmubl"` on supported PMU-based laptops, maps logical brightness to PMU values, and coordinates with suspend/resume.

Risks: curve initialization uses descending min/max values (`0x46` to `0x0E`), so behavior depends on hardware semantics; no `get_brightness` op; initialization includes old-model autosave quirks based on machine compatibility.

Study notes: nonzero brightness first sets level then explicitly powers backlight on; zero brightness only powers it off; autosaved brightness is read using PMU command `0xd9`.

## `sources/bpf-next/drivers/macintosh/via-pmu-event.c`
Purpose: exposes PMU-originated power and lid events as a Linux input device.

Important symbols/configuration: late init only on `PMU_KEYLARGO_BASED`; event sink `via_pmu_event(int key, int down)`; advertised capabilities `KEY_POWER` and `SW_LID`.

Dependencies: input subsystem, PMU model query, event IDs from `via-pmu-event.h`.

Integration role: helper for `via-pmu.c` environment interrupt handling, turning PMU event bits into standard input events.

Risks: no teardown path; silently ignores events if initialization never ran.

Study notes: this file contains only the input-device side; actual PMU event decoding happens in `via-pmu.c`.

## `sources/bpf-next/drivers/macintosh/via-pmu-event.h`
Purpose: shared PMU event identifiers and function declaration.

Important symbols/configuration: `PMU_EVT_POWER`, `PMU_EVT_LID`, `via_pmu_event()` prototype.

Dependencies: none beyond consumers.

Integration role: links `via-pmu.c` event decoding to `via-pmu-event.c`.

Risks: only two event types are defined; extension would require coordinated producer/consumer updates.

Study notes: SPDX-marked GPL-2.0 header, unlike some neighboring legacy files.

## `sources/bpf-next/drivers/macintosh/via-pmu-led.c`
Purpose: LED class interface for a PMU-controlled front LED.

Important symbols/configuration: async request state `pmu_blink_req`, `requested_change`; completion callback `pmu_req_done()`; LED classdev `pmu_led` named `"pmu-led::front"`.

Dependencies: PMU request API, LED subsystem, OF root model matching.

Integration role: on specific KeyLargo-based PowerBook/iBook/PowerMac models, registers a LED class device and translates brightness on/off into PMU command `0xee,4,0,<state>`.

Risks: only remembers the latest pending change; no unregister path; depends on global `pmu_sys_suspended`; supports only `LED_OFF`/`LED_FULL`.

Study notes: the callback reissues a request if a newer state arrived while the prior PMU request was in flight, effectively coalescing updates.

## `sources/bpf-next/drivers/macintosh/via-pmu.c`
Purpose: main PMU driver for PowerBooks/PowerMacs, covering low-level VIA protocol, ADB bridging, power/battery management, suspend/resume, `/proc/pmu`, and `/dev/pmu`.

Important symbols/configuration: large PMU opcode length table `pmu_data_len[256][2]`; protocol state machines `pmu_state` and `int_data_state`; request queues `current_req`, `req_awaiting_reply`; battery globals `pmu_battery_count`, `pmu_batteries[]`, `pmu_power_flags`; IRQ/statistics handling; public APIs `pmu_request()`, `pmu_queue_request()`, `pmu_poll()`, `pmu_wait_complete()`, `pmu_suspend()/resume()`.

Dependencies: VIA MMIO, PMAC feature calls, ADB/CUDA/PMU interfaces, procfs, miscdevice, suspend/syscore infrastructure, backlight and event helper modules, OF discovery on PPC.

Integration role: early platform bring-up via `find_via_pmu()`, request/interrupt engine for PMU commands, translation layer for ADB and CUDA-style operations, battery polling and publication, user-visible control devices, and machine-specific sleep/shutdown/restart flows.

Risks: very large legacy driver with many global mutable states and architecture/model conditionals; protocol timing is hand-managed and sensitive; interrupt buffering uses two small fixed slots; suspend paths rely on machine-specific low-level assumptions; `/dev/pmu` write path is effectively stubbed.

Study notes: KeyLargo systems use an extra GPIO interrupt source; PMU ADB autopoll is implemented by PMU commands rather than direct bus toggling; sleep paths differ sharply across Ohare/Grackle/Core99; environment interrupts feed both battery refresh and `via_pmu_event()`.

## `sources/bpf-next/drivers/macintosh/windfarm.h`
Purpose: shared core interface for Windfarm thermal-control components.

Important symbols/configuration: `struct wf_control_ops` / `struct wf_control`; `struct wf_sensor_ops` / `struct wf_sensor`; control types `WF_CONTROL_TYPE_*`; event IDs `WF_EVENT_*`; overtemp helpers `wf_set_overtemp()` / `wf_clear_overtemp()`.

Dependencies: kref, list, notifier, device/module types.

Integration role: defines the registration and lifetime contracts used by Windfarm sensor/control drivers and clients, including notifier-based event distribution.

Risks: notifier callbacks are documented as racy with module lifetime and constrained by internal mutex locking; actual semantics rely on external implementation not shown here.

Study notes: sensor/control values use signed 16.16 fixed-point conventions; inline helpers wrap ops lookups for set/get/min/max behavior.

## `sources/bpf-next/drivers/macintosh/windfarm_ad7417_sensor.c`
Purpose: Windfarm sensor driver for AD7417 temperature/ADC chips on supported PowerMac/Xserve systems.

Important symbols/configuration: per-chip `struct wf_ad7417_priv`; sensor getters `wf_ad7417_temp_get()` and `wf_ad7417_adc_get()`; ADC scaling constants; chip init `wf_ad7417_init_chip()`; registration helper `wf_ad7417_add_sensor()`.

Dependencies: I2C, OF `hwsensor-location`, Windfarm core (`windfarm.h`), MPU calibration data from `windfarm_mpu.h`.

Integration role: binds to AD7417 I2C devices on PowerMac7,2/7,3/RackMac3,1, determines CPU A vs B from location strings, fetches MPU calibration, then registers five Windfarm sensors: ambient temp, diode temp, 12V current, CPU voltage, CPU current.

Risks: repeated I2C retry loop returns generic `-1` on failure rather than richer errno; location parsing is string-prefix based; fixed sensor naming is hard-coded because DT child nodes are not used.

Study notes: temperature reads are direct 8.8 fixed-point; ADC channel 1 conversion uses MPU diode calibration coefficients, while channels 2-4 use fixed scales from Apple/Darwin data.
