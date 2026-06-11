## `sources/bpf-next/drivers/macintosh/windfarm_core.c`
- Purpose: core registry and scheduler for Windfarm. It owns global sensor/control lists, a `platform_device` named `"windfarm"`, a 1 Hz kernel thread, and a blocking notifier chain used by machine-specific control-loop clients.
- Key symbols: `wf_register_control()`, `wf_register_sensor()`, `wf_register_client()`, `wf_set_overtemp()/wf_clear_overtemp()`, `wf_thread_func()`, `wf_notify()`. Sysfs attributes are attached directly to `wf_platform_device.dev`.
- Dependencies/integration: all other Windfarm modules depend on this API shape from `windfarm.h`; clients receive `WF_EVENT_NEW_*`, `WF_EVENT_TICK`, and overtemp events.
- Risks: unregister paths do not call `device_remove_file()`, so sysfs lifetime is tied to kref/free with no explicit removal visible here. Notifications are emitted while `wf_lock` is held, which makes callback reentrancy/lifetime coupling important. There is no removal event for clients.

## `sources/bpf-next/drivers/macintosh/windfarm_cpufreq_clamp.c`
- Purpose: exposes a boolean Windfarm control `"cpufreq-clamp"` that constrains CPU0’s max frequency through PM QoS/Freq QoS.
- Key symbols: `clamp_set()` toggles between `min_freq` and `max_freq`; `qos_req` is registered with `FREQ_QOS_MAX`; `clamped` is the readable state.
- Dependencies/integration: depends on `cpufreq_cpu_get(0)`, `freq_qos_add_request()`, and the Windfarm control registry. Machine control loops use this control as an emergency throttle path.
- Risks/study notes: policy is taken only from CPU0, so multi-policy systems would not be represented here. `get_cpu_device(0)` is only used as an existence check. Cleanup removes the QoS request only if init completed far enough to create the control.

## `sources/bpf-next/drivers/macintosh/windfarm_fcu_controls.c`
- Purpose: discovers and exposes FCU-backed fan controls over I2C for PowerMac/Xserve systems, supporting both RPM and PWM fans.
- Key symbols: `wf_fcu_priv`, `wf_fcu_fan`, `wf_fcu_read_reg()/wf_fcu_write_reg()`, `wf_fcu_add_fan()`, `wf_fcu_lookup_fans()`, `wf_fcu_default_fans()`. Fan names are normalized from DT `location` strings.
- Dependencies/integration: depends on I2C, OF child nodes, and `windfarm_mpu.h` for per-CPU EEPROM min/max data. Controls are registered into the Windfarm core and then consumed by machine-specific PID loops.
- Risks: device-tree string matching is strict and table-driven; unsupported/misaligned `location` values simply drop fans. RPM encoding depends on `rpm_shift` read from FCU init. Current code assumes small register payloads; `wf_fcu_write_reg()` has a fixed stack buffer of 16 bytes.

## `sources/bpf-next/drivers/macintosh/windfarm_lm75_sensor.c`
- Purpose: exposes LM75/DS1775 temperature sensors as Windfarm sensors, with lazy chip initialization on first read.
- Key symbols: `struct wf_lm75_sensor`, `wf_lm75_get()`, `wf_lm75_probe()`. First read clears the shutdown bit in config register 1, then waits 200 ms.
- Dependencies/integration: I2C SMBus access, OF `hwsensor-location` naming, and Windfarm sensor registration. Output is fixed-point temperature (`data << 8`).
- Risks/study notes: `ds1775` is detected and stored but not used to change the read/convert path. Only a hardcoded set of location strings is accepted, so unsupported boards silently lose this sensor. Error handling trusts SMBus return widths and does not distinguish sensor fault states.

## `sources/bpf-next/drivers/macintosh/windfarm_lm87_sensor.c`
- Purpose: exposes only the LM87 internal temperature channel relevant to Windfarm.
- Key symbols: `wf_lm87_read_reg()` with retry logic, `wf_lm87_get()`, probe-time scan of child nodes for `"int-temp"` and location substrings `"DIMM"` or `"Processors"`.
- Dependencies/integration: I2C raw send/recv, OF child-node inspection, and Windfarm registration. Module init is gated to `RackMac3,1`.
- Risks: most LM87 functionality is intentionally ignored; only one internal temp path is surfaced. Naming depends on OF child structure rather than the parent device alone. Unsupported layouts return `-ENODEV` and the control loops must tolerate missing sensors.

## `sources/bpf-next/drivers/macintosh/windfarm_max6690_sensor.c`
- Purpose: exposes MAX6690 external ambient temperature as a Windfarm sensor.
- Key symbols: `wf_max6690_get()`, `MAX6690_EXTERNAL_TEMP`, location-to-name mapping for `"backside-temp"`, `"north-bridge-temp"`, and `"gpu-temp"`.
- Dependencies/integration: I2C SMBus byte reads, OF `hwsensor-location`, Windfarm sensor registration.
- Risks/study notes: internal temperature exists in hardware but is not exported. Probe success depends entirely on a small set of location strings. Firmware is assumed to initialize the chip.

## `sources/bpf-next/drivers/macintosh/windfarm_mpu.h`
- Purpose: describes the G5 MPU EEPROM binary layout and provides `wf_get_mpu()` to fetch per-CPU calibration data from OF.
- Key symbols: `struct mpu_data` fields such as `ttarget`, `tmax`, `pid_gp/gr/gd`, fan min/max, and pump part-number bytes; `wf_get_mpu(int cpu)`.
- Dependencies/integration: consumed by FCU control setup and several machine-specific PID drivers (`pm72`, `rm31`). Path construction is hardcoded to `/u3@0,f8000000/i2c@f8001000/cpuid@a%d`.
- Risks: `wf_get_mpu()` returns a property pointer after dropping the node reference; the comment explicitly relies on PowerMac OF nodes being immutable. Structure layout is ABI-like and must match EEPROM byte ordering exactly.

## `sources/bpf-next/drivers/macintosh/windfarm_pid.c`
- Purpose: implements the two fixed-point PID helpers used by the Windfarm control loops.
- Key symbols: `wf_pid_init()/wf_pid_run()` for generic loops, `wf_cpu_pid_init()/wf_cpu_pid_run()` for CPU power+temperature loops. Math uses 64-bit accumulators and right shifts of `36`/`20`.
- Dependencies/integration: consumed broadly by `pm72`, `pm81`, `pm91`, `pm112`, `pm121`, and `rm31`.
- Risks/study notes: there is no internal validation of `history_len`; callers must keep it within the bounds from `windfarm_pid.h`. Tuning assumes fixed-point units chosen by platform firmware/EEPROM data.

## `sources/bpf-next/drivers/macintosh/windfarm_pid.h`
- Purpose: declares the PID parameter/state structs and history limits used across Windfarm.
- Key symbols: `WF_PID_MAX_HISTORY`, `WF_CPU_PID_MAX_HISTORY`, `struct wf_pid_param`, `struct wf_cpu_pid_param`, and the associated state structs.
- Dependencies/integration: defines the in-memory contract between platform drivers and `windfarm_pid.c`.
- Risks/study notes: the comments note that on-the-fly parameter updates are not supported. The CPU state uses `powers[WF_PID_MAX_HISTORY]` even though a separate `WF_CPU_PID_MAX_HISTORY` macro exists; both are 32 here, so it works but the naming is easy to misread.

## `sources/bpf-next/drivers/macintosh/windfarm_pm112.c`
- Purpose: thermal control logic for `PowerMac11,2` (dual-core desktop G5), combining per-core CPU loops with backside, slots, and drive-bay loops.
- Key symbols: `create_cpu_loop()` pulls PID/FVT data from SMU SAT partitions, `cpu_fans_tick()`, `cpu_check_overtemp()`, `pm112_tick()`, and notifier handlers that bind controls/sensors by Windfarm name.
- Dependencies/integration: depends on `windfarm_smu_*`, `windfarm_lm75_sensor`, `windfarm_max6690_sensor`, `windfarm_cpufreq_clamp`, and exported `smu_sat_get_sdb_partition()`. It is a `platform_driver` bound to the core `"windfarm"` device.
- Risks: `cpu_thist` is not prefilled on first use, so average overtemp starts from zeros and ramps in over time. `pm112_remove()` unregisters the notifier but never releases refs acquired by `wf_get_control()/wf_get_sensor()`. Overtemp thresholds are duplicated in macros, including a repeated `HIGH_OVER_IMMEDIATE` define.

## `sources/bpf-next/drivers/macintosh/windfarm_pm121.c`
- Purpose: thermal control for `PowerMac12,1` iMac G5 iSight, with hardcoded Darwin-derived loop parameters plus model-specific correction/rubber-banding logic.
- Key symbols: `pm121_correct()`, `pm121_connect()`, `pm121_create_sys_fans()`, `pm121_create_cpu_fans()`, and loop parameter tables `pm121_sys_all_params`, `corrections`, `pm121_connections`.
- Dependencies/integration: uses Windfarm sensors/controls, SMU SDB partitions, and the generic PID helpers. Startup requests multiple helper modules and then registers as a `"windfarm"` platform client.
- Risks: `pm121_connection = &pm121_connections[pm121_mach_model - 2]` assumes only model IDs 2 or 3. `pm121_connect()` appears to fetch `controls[control_id]` instead of the reference control named by `ref_id`, which is suspicious relative to the comments/debug string. Remove path does not release acquired control/sensor refs or free loop state.

## `sources/bpf-next/drivers/macintosh/windfarm_pm72.c`
- Purpose: desktop G5 (`PowerMac7,2`/`7,3`) thermal controller using MPU EEPROM calibration, FCU fans, and optional liquid-cooling pump support.
- Key symbols: split vs combined CPU algorithms (`cpu_fans_tick_split()` / `cpu_fans_tick_combined()`), `cpu_setup_pid()`, `backside_setup_pid()`, `drives_setup_pid()`, `cpu_pid_combined`.
- Dependencies/integration: consumes `wf_get_mpu()`, FCU controls, LM75/AD7417/MAX6690 sensors, and the cpufreq clamp control. It uses wrapper helpers like `wf_sensor_get()` and `wf_control_set()`.
- Risks: notifier handlers store raw sensor/control pointers without visible `wf_get_*()` ref acquisition, so lifetime safety depends on the core and unload assumptions. Slots fan is forced to constant `40%` PWM because no full model is implemented. Like other G5 controllers, overtemp handling can call `machine_power_off()` directly.

## `sources/bpf-next/drivers/macintosh/windfarm_pm81.c`
- Purpose: iMac G5 (`PowerMac8,1`/`8,2`) thermal logic with one system-fan loop and one CPU-fan loop using model-specific scaling tables.
- Key symbols: `wf_smu_create_sys_fans()`, `wf_smu_sys_fans_tick()`, `wf_smu_create_cpu_fans()`, `wf_smu_cpu_fans_tick()`, and the config table `wf_smu_sys_all_params`.
- Dependencies/integration: depends on SMU sensor/control modules and generic PID helpers. Uses Windfarm notifier events and clamps CPU frequency on failure/overtemp.
- Risks/study notes: remove path documents known races explicitly and uses `msleep(1000)` as a crude barrier before `wf_put_*()` cleanup. Model-dependent presence of `fan_hd` is handled, but most naming assumptions are still string-based. Overtemp is surfaced through core `wf_set_overtemp()/wf_clear_overtemp()`.

## `sources/bpf-next/drivers/macintosh/windfarm_pm91.c`
- Purpose: SMU-based single-CPU desktop G5 (`PowerMac9,1`) controller with separate CPU, drive-bay, and slots fan loops.
- Key symbols: `wf_smu_create_cpu_fans()`, `wf_smu_create_drive_fans()`, `wf_smu_create_slots_fans()`, plus their `*_tick()` functions. CPU output is mirrored across up to three CPU fans.
- Dependencies/integration: relies on SMU sensors/controls and the generic PID helpers; binds to the Windfarm core via notifier events.
- Risks: same documented unload race pattern as `pm81`, including delayed teardown and manual `wf_put_*()` cleanup. Drive/slots PID behavior changes with control type because `param.additive` depends on `WF_CONTROL_RPM_FAN` vs PWM. Overtemp criteria for slots power are intentionally left disabled.

## `sources/bpf-next/drivers/macintosh/windfarm_rm31.c`
- Purpose: RackMac3,1 (Xserve G5) thermal controller with per-CPU fan triplets, backside/slots loops, and DIMM-temperature clamping.
- Key symbols: `cpu_fans_tick()`, `backside_fan_tick()`, `slots_fan_tick()`, `dimms_pid`, `dimms_output_clamp`, `cpu_setup_pid()`.
- Dependencies/integration: uses MPU calibration, FCU controls, LM75/LM87/AD7417/MAX6690 sensors, and cpufreq clamp. Control naming matches RackMac fan labels (`cpu-fan-a-*`, etc.).
- Risks: raw pointer capture in notifier callbacks has the same lifetime assumptions as `pm72`. DIMM temperature can raise the minimum CPU fan command indirectly, so CPU and backside loops are coupled. Init log text says “desktop G5,” which looks like a copied message rather than a separate behavior issue.

## `sources/bpf-next/drivers/macintosh/windfarm_smu_controls.c`
- Purpose: discovers SMU-managed fans from OF and exposes them as Windfarm controls.
- Key symbols: `struct smu_fan_control`, `smu_set_fan()`, `smu_fan_create()`, and the global `smu_supports_new_fans_ops` fallback from “new” to “old” SMU fan command format.
- Dependencies/integration: depends on SMU command queueing, OF `rpm-fans`/`pwm-fans` nodes, and Windfarm control registration. Name normalization is entirely based on `location` strings.
- Risks: `get_value` returns cached last-written state rather than hardware state. Location-string handling is hand-maintained and case-sensitive in many branches. The command buffers write `u16` values via casts, so endianness/alignment assumptions are baked in.

## `sources/bpf-next/drivers/macintosh/windfarm_smu_sat.c`
- Purpose: exposes SMU “satellite” controller sensors and exports `smu_sat_get_sdb_partition()` for other thermal drivers.
- Key symbols: `struct wf_sat`, `struct wf_sat_sensor`, `wf_sat_read_cache()`, `wf_sat_sensor_get()`, `smu_sat_get_sdb_partition()`. Sensor cache age is capped at `800 ms`.
- Dependencies/integration: I2C SMBus access, OF child node inspection, Windfarm registration, and global `sats[2]` lookup by chip index. `pm112` pulls SAT SDB partitions through the exported helper.
- Risks/study notes: `smu_sat_get_sdb_partition()` allocates and returns a buffer the caller must free. Sensor naming encodes core numbers (`cpu-temp-%d`, `cpu-power-%d`). Global `sats[]` makes presence/removal of SAT devices observable process-wide.

## `sources/bpf-next/drivers/macintosh/windfarm_smu_sensors.c`
- Purpose: exposes base SMU ADC sensors and synthesizes a `"cpu-power"` sensor from voltage/current readings and calibration partitions.
- Key symbols: calibration globals `cpuvcp`, `cpudiode`, `slotspow`, `debugswitches`; sensor constructors `smu_ads_create()` and `smu_cpu_power_create()`; conversion paths `smu_cputemp_get()`, `smu_cpuamp_get()`, `smu_cpuvolt_get()`, `smu_slotspow_get()`.
- Dependencies/integration: SMU simple command queue, OF sensor nodes, SDB partitions, and Windfarm sensor registration. `smu_cpu_power` optionally uses a quadratic transform on selected machine families.
- Risks: calibration pointers come straight from SDB partition memory and are assumed valid for module lifetime. Fake-voltage mode is selected by a debug-switch bit, materially changing power output. Only one combined CPU power sensor name (`"cpu-power"`) is created here, unlike SAT-based multi-core naming.

## `sources/bpf-next/drivers/mailbox/Kconfig`
- Purpose: top-level configuration menu for mailbox controller support, defining controller/test client symbols and their dependencies/defaults.
- Key symbols/config: `menuconfig MAILBOX`, per-driver `config` entries like `ARM_MHU`, `ARM_MHU_V2`, `QCOM_IPCC`, `RISCV_SBI_MPXY_MBOX`, and test/config-only options like `MAILBOX_TEST`.
- Dependencies/integration: drives which objects from `drivers/mailbox/Makefile` are built; many entries are gated by architecture, OF, ACPI, or `COMPILE_TEST`.
- Risks/study notes: this file mixes `bool` and `tristate` symbols, so build/link expectations differ per driver. Some defaults are arch-tied (`default ARCH_K3`, `default RISCV`), which matters when mapping config to produced modules.

## `sources/bpf-next/drivers/mailbox/Makefile`
- Purpose: maps mailbox Kconfig symbols to concrete object files.
- Key symbols/config: `obj-$(CONFIG_MAILBOX) += mailbox.o`, per-driver mappings, and the notable `CONFIG_ARM_MHU` pairing of both `arm_mhu.o` and `arm_mhu_db.o`.
- Dependencies/integration: is the build-side bridge from `Kconfig` to linked objects/modules; module names follow object filenames unless combined elsewhere by kbuild rules.
- Risks/study notes: a single config symbol can enable multiple implementations (`ARM_MHU` builds both classic and doorbell variants). This file is the quickest way to confirm whether a feature lives under a shared or distinct Kconfig gate.

## `sources/bpf-next/drivers/mailbox/arm_mhu.c`
- Purpose: classic ARM MHU AMBA mailbox controller driver with three fixed physical channels.
- Key symbols: register offsets `INTR_STAT_OFS/SET/CLR`, `MHU_LP/HP/SEC_OFFSET`, `struct arm_mhu`, `mhu_rx_interrupt()`, `mhu_send_data()`, `mhu_startup()/shutdown()`.
- Dependencies/integration: AMBA bus, OF compatibility `"arm,mhu"`, Linux mailbox controller API. Exposes 3 `mbox_chan`s directly with raw `u32` payloads.
- Risks: TX completion is polling-based (`txdone_poll = true`) and `last_tx_done()` just checks the TX status register. IRQ is requested on channel startup rather than probe, so client open/close affects IRQ lifetime.

## `sources/bpf-next/drivers/mailbox/arm_mhu_db.c`
- Purpose: doorbell-oriented ARM MHU variant that subdivides physical channels into logical doorbells selected through OF translation.
- Key symbols: `struct mhu_db_channel`, `mhu_db_mbox_xlate()` expecting `(pchan, doorbell)`, `mhu_db_mbox_rx_handler()`, `mhu_db_last_tx_done()`.
- Dependencies/integration: same MHU hardware/register map as `arm_mhu.c`, but exposed through a dynamic mailbox allocation model. `#mbox-cells` must be `2`.
- Risks/study notes: `MHU_CHAN_MAX` is hard-capped at 20 even though the hardware model exposes up to 32 doorbells per physical channel. Shutdown manually frees `con_priv` with `devm_kfree()`. RX handler reports unregistered doorbells as errors instead of masking them away.

## `sources/bpf-next/drivers/mailbox/arm_mhuv2.c`
- Purpose: full ARM MHUv2 driver supporting separate sender/receiver frames and mixed transport protocols (doorbell and data-transfer) configured from DT.
- Key symbols: packed register structs for sender/receiver frames, `enum mhuv2_transport_protocol`, `struct mhuv2_mbox_chan_priv`, protocol op tables `mhuv2_doorbell_ops` / `mhuv2_data_transfer_ops`, `mhuv2_parse_channels()`, `mhuv2_mbox_of_xlate()`.
- Dependencies/integration: AMBA, OF, mailbox framework, and `linux/mailbox/arm_mhuv2_message.h`. Sender/receiver are separate compatibles (`"arm,mhuv2-tx"` / `"arm,mhuv2-rx"`), and `arm,mhuv2-protocols` drives logical channel layout.
- Risks: several paths busy-wait (`while (!access_ready)`, repeated `last_tx_done()` polling in data transfer). Data-transfer mode forbids a zero first word in each round because receiver interrupt generation depends on the last window write. Channel/window math is dense and protocol-table driven, so DT mistakes can produce subtle misrouting rather than simple probe failure.
