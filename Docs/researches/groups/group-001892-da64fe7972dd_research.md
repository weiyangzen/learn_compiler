## `sources/bpf-next/drivers/hwmon/nct7802.c`
- Purpose: I2C `hwmon` driver for Nuvoton `NCT7802Y`, exposing temperatures, voltages, fans, PWM control, alarms, beeps, and auto-fan curve points through sysfs attribute groups.
- Important symbols: `struct nct7802_data` holds `regmap`, multi-byte access lock, and cached voltage alarm state; helpers like `nct7802_read_temp/fan/voltage()` and matching write functions encode the chip’s packed register formats; `nct7802_*_is_visible()` gates attributes based on runtime chip mode bits.
- Configuration/dependencies: depends on `i2c`, `regmap`, `hwmon`, OF child-node parsing, and bank-0 chip-ID probing via `nct7802_detect()`. `nct7802_get_channel_config()` interprets DT `channel` nodes with `reg`, `sensor-type`, and `temperature-mode`.
- Integration role: probe initializes ADC, channel mode, and voltage monitoring, then registers grouped hwmon sysfs attributes; mode bits determine whether RTD pins act as temperature inputs or voltage sensors, which directly changes exposed ABI.
- Risks: heavy reliance on register packing tables means off-by-shift mistakes are easy; `in_alarm_show()` works around a clear-on-read status register with a software cache, so concurrency and stale-status behavior are subtle; some PWM attributes are hardcoded/read-only shortcuts (`pwm1` always `255`, some `pwm*_mode` behavior fixed for channel 3).
- Study notes: useful example of older `SENSOR_DEVICE_ATTR*` sysfs-style hwmon drivers before `hwmon_ops`; visibility callbacks encode most of the feature matrix.

## `sources/bpf-next/drivers/hwmon/nct7904.c`
- Purpose: `hwmon` + watchdog driver for Nuvoton `NCT7904D`, handling banked register access for 20 voltage inputs, 12 fans, 4 PWMs, 5 board temps, and up to 8 DTS channels.
- Important symbols: `struct nct7904_data` caches bank selection, enable masks, fan modes, alarm bytes, and watchdog device; `nct7904_read_*`/`write_*` implement all hwmon ABI; `nct7904_chan_to_index[]` remaps public voltage channel numbering to hardware slots.
- Configuration/dependencies: uses raw SMBus byte/word access instead of regmap; feature presence is discovered from control registers in `nct7904_probe()` and exposed through `hwmon_channel_info` plus `is_visible` callbacks. Module params `timeout` and `nowayout` configure watchdog behavior.
- Integration role: driver builds dynamic capability masks (`fanin_mask`, `vsen_mask`, `tcpu_mask`, `has_dts`) from silicon config, so one compiled driver adapts to platform wiring and multifunction pin modes. It also registers a watchdog on the same device.
- Risks: banked access has no explicit locking, so concurrent sysfs accesses assume the hwmon core’s call pattern is safe enough; alarm handling caches clear-on-read status bits in software and may miss edge semantics if external readers touch registers; channel/type interpretation is dense, especially around `VT_ADC_MD_REG` multifunction temperature/voltage pins.
- Study notes: strong example of modern `hwmon_ops`-based design with runtime feature masks and combined watchdog support.

## `sources/bpf-next/drivers/hwmon/npcm750-pwm-fan.c`
- Purpose: platform `hwmon` driver for Nuvoton NPCM7xx/NPCM8xx PWM outputs and fan tach capture hardware, plus optional thermal cooling devices derived from DT `cooling-levels`.
- Important symbols: `struct npcm7xx_pwm_fan_data` owns MMIO bases, clocks, IRQs, per-fan sampling state, timer, and cooling devices; `npcm7xx_pwm_config_set()` drives comparator/enable/invert bits; tach path centers on `npcm7xx_fan_start_capture()`, ISR `npcm7xx_fan_isr()`, and timer-based polling `npcm7xx_fan_polling()`.
- Configuration/dependencies: depends on platform resources `pwm` and `fan`, clocks `"pwm"`/`"fan"`, 8 fan IRQs, and child DT nodes carrying `reg`, `fan-tach-ch`, and optional `cooling-levels`. Match data selects 8 PWM channels for NPCM7xx or 12 for NPCM8xx.
- Integration role: initializes PWM frequency near 25 kHz, configures tach capture hardware, registers hwmon channels conditionally based on DT-enabled fan/PWM presence, and optionally hooks each PWM into the thermal framework as a cooling device.
- Risks: ISR maps module number by subtracting from `fan_irq[0]`, assuming contiguous IRQ numbering; one shared timer is initialized inside a loop at first present fan, so timer lifecycle is minimal and there is no visible remove/shutdown cleanup; tach measurement depends on sampling state machine and timeout heuristics, making low-speed or noisy fans sensitive.
- Study notes: combines three kernel subsystems in one file (`hwmon`, `thermal`, platform MMIO/IRQ). The fan logic is hardware-centric and worth tracing with the register macros first.

## `sources/bpf-next/drivers/hwmon/nsa320-hwmon.c`
- Purpose: board-specific hwmon driver for ZyXEL NSA320 MCU-based temperature and fan telemetry, using GPIO bit-banging rather than a standard bus controller.
- Important symbols: `struct nsa320_hwmon` caches GPIO descriptors and one-second data cache; `nsa320_hwmon_update()` clocks a 32-bit word out of the Holtek MCU, validates `MAGIC_NUMBER`, and caches the raw packet.
- Configuration/dependencies: requires DT-compatible `zyxel,nsa320-mcu` and three GPIOs named `act`, `clk`, `data`. Attributes are simple labels plus `temp1_input` and `fan1_input`.
- Integration role: exposes a tiny platform-specific monitoring ABI for a NAS board whose firmware-provided MCU protocol is not otherwise discoverable.
- Risks: timing is critical and hardcoded (`msleep(100)` plus per-bit `usleep_range(100,200)`), so portability to clones or future MCU revisions is limited; failed reads return negative values stored in a signed 32-bit variable that otherwise carries unsigned packed data.
- Study notes: useful as a minimal example of GPIO-serialized sensor transport and simple jiffies-based caching.

## `sources/bpf-next/drivers/hwmon/ntc_thermistor.c`
- Purpose: generic platform hwmon driver for many NTC thermistor parts, converting ADC voltage readings into resistance and then into temperature using static compensation tables.
- Important symbols: large `ntc_compensation` tables define ohm-to-°C points; `struct ntc_data` stores divider configuration and an IIO voltage channel; `get_ohm_of_thermistor()`, `lookup_comp()`, and `get_temp_mc()` implement divider math, bounds checking, binary search, and interpolation.
- Configuration/dependencies: depends on an IIO voltage channel and device properties `pullup-uv`, `pullup-ohm`, `pulldown-ohm`, plus optional `connected-positive`; OF and platform IDs select which compensation table to use.
- Integration role: bridges IIO ADC consumers into the hwmon ABI, giving boards a reusable thermistor path without custom drivers. `HWMON_C_REGISTER_TZ` also signals thermal-zone registration support.
- Risks: fallback ADC scaling assumes 12-bit resolution if processed conversion is unavailable; out-of-range voltage/resistance returns `-ENODATA`, so bad divider configuration silently manifests as missing readings; compensation accuracy is table-limited and interpolation is linear between discrete points.
- Study notes: the core logic is reusable and self-contained; the property validation in probe is the critical setup contract for any board using this driver.

## `sources/bpf-next/drivers/hwmon/nzxt-kraken2.c`
- Purpose: HID hwmon driver for NZXT Kraken X42/X52/X62/X72 AIO coolers, consuming asynchronous status reports for coolant temperature, fan RPM, and pump RPM.
- Important symbols: `struct kraken2_priv_data` stores last sensor values and timestamp; `kraken2_raw_event()` parses report ID `0x04`; `kraken2_read()` rejects stale data after `STATUS_VALIDITY`.
- Configuration/dependencies: depends on HID raw-event delivery; no writable controls are exposed, only read-only hwmon channels with labels.
- Integration role: very thin translation layer from vendor HID telemetry to standard hwmon sysfs, while preserving `hidraw` access for existing userspace tooling.
- Risks: the device does not answer `Get_Report` for status, so the driver is entirely passive and becomes unreadable if reports stop; temperature fractional-byte interpretation is inferred rather than specified.
- Study notes: simplest of the NZXT HID drivers here; useful baseline before reading the more stateful Kraken 3 implementation.

## `sources/bpf-next/drivers/hwmon/nzxt-kraken3.c`
- Purpose: HID hwmon driver for newer NZXT Kraken X53/Z53/2023 families, supporting telemetry plus writable pump/fan duty control and custom 40-point temperature curves.
- Important symbols: `struct kraken3_data` manages HID buffer, completions, locks, cached sensor values, device kind, firmware version, and per-channel control state; `kraken3_write_curve()` and `kraken3_write_fixed_duty()` serialize vendor control reports; `kraken3_raw_event()` handles firmware and status reports, fault detection, and completion signaling.
- Configuration/dependencies: HID raw reports plus debugfs for firmware version; device kind selected from USB product ID; extra sysfs group exports `tempX_auto_pointY_pwm` write-only curve points. `X53` is async-only, while `Z53`/`KRAKEN2023` can be polled by command.
- Integration role: adapts a vendor-specific control protocol into standard hwmon PWM semantics, including `pwm_enable` modes (`off/manual/curve`) and cached duty reporting so fancontrol-like tools behave correctly.
- Risks: synchronization is subtle: stale reads can trigger blocking waits, reinit of completions is guarded by a spinlock, and report timing differs by device family; `kraken3_info` advertises more fan channels than many devices actually expose, relying on visibility callbacks to hide extras; control is curve-based under the hood, so “fixed duty” is emulated by flattening the curve.
- Study notes: the most protocol-heavy NZXT driver here. The distinction between X-series passive status flow and Z/2023 request-response flow is the key design split.

## `sources/bpf-next/drivers/hwmon/nzxt-smart2.c`
- Purpose: reverse-engineered HID hwmon driver for NZXT Smart Device V2 / RGB & Fan Controller, exposing per-channel fan RPM, duty, voltage, current, and update interval control.
- Important symbols: packed report structs (`fan_config_report`, `fan_status_report`, `set_fan_speed_report`) document the reverse-engineered protocol; `struct drvdata` combines waitqueue-backed state flags, a mutex-protected output buffer, and cached measurements; `handle_fan_config_report()` and `handle_fan_status_report()` populate runtime state from input reports.
- Configuration/dependencies: HID raw events and output reports; update interval is configurable through `hwmon_chip_update_interval`; channel count is fixed to 3 although report layout reserves 8 slots.
- Integration role: converts asynchronous HID status plus one-shot fan-detect and fan-set commands into a stable hwmon ABI that is friendly to `pwmconfig`/`fancontrol`, including writable `pwm*_enable` behavior as a compatibility workaround.
- Risks: initialization ordering matters because fan-detect resets PWM values, so status reports are ignored until config arrives; reads may block waiting for first config/status report; write paths optimistically update cached duty immediately, so short-term reported state can diverge from hardware if a command is ignored.
- Study notes: good example of a driver explicitly shaped around userspace tool behavior, not just hardware capability.

## `sources/bpf-next/drivers/hwmon/occ/Kconfig`
- Purpose: Kconfig entries for IBM OCC hwmon support, split into transport-specific frontends for POWER8 over I2C and POWER9 over SBE/FSI, both selecting common `SENSORS_OCC`.
- Important symbols/configuration: `SENSORS_OCC_P8_I2C` depends on `I2C`; `SENSORS_OCC_P9_SBE` depends on `FSI_OCC`; hidden `SENSORS_OCC` builds shared code.
- Integration role: defines the feature toggles that cause the common OCC parsing/sysfs layer and one or both transport drivers to build.
- Risks/study notes: module names are transport-specific (`occ-p8-hwmon`, `occ-p9-hwmon`), while common code is not directly user-selectable.

## `sources/bpf-next/drivers/hwmon/occ/Makefile`
- Purpose: build wiring for OCC common code and transport drivers.
- Important symbols/configuration: `occ-hwmon-common-objs := common.o sysfs.o`; transport objects are `p8_i2c.o` and `p9_sbe.o`; `obj-*` lines tie them to `CONFIG_SENSORS_OCC*`.
- Integration role: common parser/sysfs code is always linked when hidden `CONFIG_SENSORS_OCC` is selected by either transport option.
- Risks/study notes: layout makes the common code a separate object library rather than duplicated into each frontend.

## `sources/bpf-next/drivers/hwmon/occ/common.c`
- Purpose: core OCC polling, response parsing, dynamic hwmon attribute creation, and common activation/lifecycle logic shared by POWER8 and POWER9+ transports.
- Important symbols: `struct temp_sensor_*`, `freq_sensor_*`, `power_sensor_*`, `caps_sensor_*`, and `extended_sensor` describe multiple OCC sensor-format versions; `occ_poll()` sends the standard poll command and tracks communication/safe-state errors; `occ_setup_sensor_attrs()` dynamically creates sysfs attributes based on parsed blocks and versions.
- Configuration/dependencies: relies on transport-supplied `occ->send_cmd`, `powr_sample_time_us`, and `poll_cmd_data`; uses hwmon sysfs attribute helpers rather than `hwmon_ops`; `occ_parse_poll_response()` discovers sensor blocks by four-character eyecatchers like `TEMP`, `POWR`, `CAPS`, `EXTN`.
- Integration role: this file is the ABI heart of OCC support. It hides transport details and turns a versioned OCC binary response into stable hwmon files such as `tempX_input`, `powerX_average`, capability caps, and extended sensor views.
- Risks: sensor ABI is dynamically synthesized, so OCC format/version changes directly affect which files appear; many code paths interpret packed big-endian structures with version-specific semantics, which is error-prone; power-cap write support (`occ_set_user_power_cap`) assumes a specific command contract.
- Study notes: read this together with `common.h` and `sysfs.c`. The dynamic attribute builder is the main complexity, especially the special handling for power format `0xA0`.

## `sources/bpf-next/drivers/hwmon/occ/common.h`
- Purpose: shared OCC protocol and state definitions for transport and common layers.
- Important symbols: `struct occ_response`, poll-response headers, sensor block headers, `struct occ_sensor/occ_sensors`, dynamic `struct occ_attribute`, and the main `struct occ` state container with transport callback `send_cmd`.
- Configuration/dependencies: establishes the fixed response buffer size `OCC_RESP_DATA_BYTES` and the common lifecycle APIs `occ_setup()`, `occ_active()`, `occ_shutdown()`, `occ_update_response()`.
- Integration role: contract boundary between transport drivers (`p8_i2c.c`, `p9_sbe.c`) and the parser/sysfs code.
- Risks/study notes: packed structures and big-endian fields are central; `struct occ` also stores previous state snapshots for sysfs notifications, not just transport data.

## `sources/bpf-next/drivers/hwmon/occ/p8_i2c.c`
- Purpose: POWER8 OCC transport driver using an I2C-connected on-chip control bridge (OCB) exposed to a BMC.
- Important symbols: `p8_i2c_occ_getscom()/putscom()` perform shifted-address SCOM reads/writes over I2C; `p8_i2c_occ_send_cmd()` writes the OCC command into SRAM, triggers attention, polls for completion, decodes OCC return codes, and fetches the full response.
- Configuration/dependencies: depends on an IBM-compatible I2C device and low-level OCB register/SRAM addresses (`OCB_ADDR`, `OCB_DATA1`, `OCB_DATA3`, `OCC_SRAM_ADDR_CMD/RESP`). It sets `powr_sample_time_us = 250` and poll data byte `0x10`.
- Integration role: fills the `occ->send_cmd` transport hook and then hands off everything else to `occ_setup()`.
- Risks: transport is timing/poll-loop based with fixed timeout/retry cadence; endian handling is delicate because SRAM/OCC framing and I2C transfer layout differ; includes `linux/fsi-occ.h` for OCC response constants even though transport is I2C.
- Study notes: best read after `common.c`; nearly all logic here is bus marshaling and OCC command lifecycle.

## `sources/bpf-next/drivers/hwmon/occ/p9_sbe.c`
- Purpose: POWER9/POWER10 OCC transport driver using SBE FIFO over FSI, with FFDC capture for SBE-side failures.
- Important symbols: `struct p9_sbe_occ` extends `struct occ` with SBE error/FFDC storage; `p9_sbe_occ_send_cmd()` wraps `fsi_occ_submit()`, retries checksum errors, translates OCC return codes, and stores FFDC blobs on transport errors; `bin_attr_ffdc` exposes the saved data as a binary sysfs file.
- Configuration/dependencies: platform driver matched via OF (`ibm,p9-occ-hwmon`, `ibm,p10-occ-hwmon`), requires a parent SBE/FSI device. Sets `powr_sample_time_us = 500` and poll data byte `0x20`.
- Integration role: newer OCC transport frontend that plugs into the same common parser/sysfs layer but adds diagnostic FFDC retrieval for host/SBE failures.
- Risks: FFDC is only preserved for the first outstanding SBE error until read out; retry policy only special-cases `-EBADE`; probe suppresses `-ESHUTDOWN` into `-ENODEV`, which avoids noise but can hide host-state context.
- Study notes: this file’s main added value over the P8 frontend is error handling/diagnostics, not polling semantics.

## `sources/bpf-next/drivers/hwmon/occ/sysfs.c`
- Purpose: auxiliary sysfs control/status layer for OCC-global state outside per-sensor dynamic attributes.
- Important symbols: exposes files like `occ_master`, `occ_active`, `occ_state`, `occs_present`, `occ_mode`, throttling flags, and `occ_error`; `occ_sysfs_poll_done()` compares current and previous OCC header bits and emits `sysfs_notify()` on state changes.
- Configuration/dependencies: consumes the poll-response header fields parsed in `common.c`; `occ_active_store()` toggles OCC activation through `occ_active()`.
- Integration role: complements the dynamic hwmon sensor files with OCC management/status metadata and asynchronous notification support for readers polling sysfs.
- Risks: only some state changes generate notifications; `occ_state` is intentionally not notified even though it may matter operationally; inactive-state reads return `0` for `occ_active` but `-ENODATA`-encoded text values for most other fields.
- Study notes: this file is the “control plane” around the sensor plane from `common.c`; the previous-value cache fields in `struct occ` exist mainly for this notification logic.
