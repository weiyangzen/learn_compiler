## `sources/bpf-next/drivers/rtc/rtc-tps6594.c`
Purpose: RTC platform driver for the TI TPS6594 PMIC, exposing time, alarm, and calibration/offset support through `rtc_class_ops`.

Important symbols/configuration:
- `struct tps6594_rtc` stores `rtc_device` and alarm IRQ.
- `NUM_TIME_REGS`, `NUM_TIME_ALARM_REGS`, `MIN_OFFSET`, `MAX_OFFSET`, `TICKS_PER_HOUR`, `PPB_MULT` define register block sizes and ppb<->hardware calibration conversion bounds.
- Core ops: `tps6594_rtc_read_time`, `tps6594_rtc_set_time`, `tps6594_rtc_read_alarm`, `tps6594_rtc_set_alarm`, `tps6594_rtc_read_offset`, `tps6594_rtc_set_offset`.
- Uses `TPS6594_BIT_GET_TIME` shadow-latch flow via `tps6594_rtc_shadow_timestamp()`.

Dependencies:
- Regmap-backed parent MFD device from `<linux/mfd/tps6594.h>`.
- RTC core, BCD helpers, PM sleep ops, platform IRQ naming (`TPS6594_IRQ_NAME_ALARM`).

Integration role:
- Sits under the TPS6594 MFD and turns PMIC RTC/alarm/calibration registers into a standard Linux RTC device.
- Probe enables the crystal, ensures the RTC is running, requests threaded alarm IRQ, and advertises wakeup capability.

Risks:
- `tps6594_rtc_set_time()` stops RTC, but if `regmap_bulk_write()` fails it returns early without restarting.
- `tps6594_rtc_set_alarm()` disables the alarm first; a write failure leaves alarm IRQ disabled.
- IRQ handler reads status but does not visibly clear alarm state there; clearing is only explicit in resume handling.

Study notes:
- Offset handling is hardware-specific: Linux offset sign is inverted before writing compensation.
- Probe’s “start/stop” comments are worth reading carefully against bit semantics; the code consistently uses helper comments rather than obvious active-high naming.

## `sources/bpf-next/drivers/rtc/rtc-twl.c`
Purpose: RTC driver for TI TWL4030/TWL6030-class PMICs, with time, alarm, wakeup, and small battery-backed NVRAM exposure.

Important symbols/configuration:
- `enum twl_class` selects `TWL_4030` vs `TWL_6030`; register maps differ (`twl4030_rtc_reg_map`, `twl6030_rtc_reg_map`).
- `struct twl_rtc` caches `rtc_irq_bits`, wake state, reg map, and PM state.
- `set_rtc_irq_bit()` / `mask_rtc_irq_bit()` manage interrupt-enable cache and hardware state.
- `twl_rtc_read_time()` contains TWL6030-specific `GET_TIME`/`RTC_V_OPT` shadow-register sequencing.
- Probe optionally registers RTC-backed NVMEM regions.

Dependencies:
- TWL I2C helper API (`twl_i2c_read*`, `twl_i2c_write*`), TWL class detection, TWL6030 interrupt mask helpers.
- Device tree presence is required in probe.

Integration role:
- Provides the RTC function for a larger TWL MFD stack.
- Bridges both RTC and battery-backed storage to generic Linux subsystems (`rtc`, `nvmem`).

Risks:
- `twl_rtc_set_time()` stops RTC before writing; a failed block write can leave the clock stopped.
- Alarm enabled state is reported from cached `rtc_irq_bits`, not freshly read hardware state.
- TWL4030 interrupt clear path has an in-code FIXME: extra ISR read may clear unrelated interrupt status.

Study notes:
- Good example of variant handling by register map indirection instead of duplicated logic.
- Wakeup state is coupled to `alarm_irq_enable`, not just suspend/resume hooks.

## `sources/bpf-next/drivers/rtc/rtc-vt8500.c`
Purpose: MMIO RTC driver for VIA/WonderMedia VT8500 SoCs, supporting basic time/alarm operations.

Important symbols/configuration:
- Register and bitfield macros describe packed BCD time/date/alarm layout in `VT8500_RTC_*`.
- `struct vt8500_rtc` holds register base, alarm IRQ, `rtc_device`, and a spinlock.
- `vt8500_rtc_read_time()` / `vt8500_rtc_set_time()` map packed registers to `rtc_time`.
- Alarm matching is enabled by writing `ALARM_ENABLE_MASK` bits into `VT8500_RTC_AS`.

Dependencies:
- MMIO via `readl`/`writel`, platform IRQ/resource APIs, OF match `via,vt8500-rtc`.

Integration role:
- Minimal RTC driver for a SoC-integrated block.
- Probe enables RTC in 24-hour mode, registers one IRQ, and exposes a bounded RTC range through 2199.

Risks:
- `INVALID_TIME_BIT`, `VT8500_RTC_WS`, `VT8500_RTC_CL`, and `VT8500_RTC_ST` are defined but unused here; invalid-time handling is not implemented.
- `vt8500_rtc_remove()` comment says “Disable alarm matching” but writes `0` to `VT8500_RTC_IS` (interrupt status), not alarm setup register.
- No locking around ordinary register reads/writes besides IRQ clear path.

Study notes:
- Century handling is a single bit folded into `tm_year`, yielding 2000-2199 support.
- Alarm stores day/hour/min/sec only; month/year matching is absent in visible hardware interface.

## `sources/bpf-next/drivers/rtc/rtc-wilco-ec.c`
Purpose: RTC frontend for the Wilco embedded controller mailbox protocol, with both read and write support.

Important symbols/configuration:
- EC command constants: `EC_COMMAND_CMOS`, `EC_CMOS_TOD_READ`, `EC_CMOS_TOD_WRITE`.
- Packed protocol structs: `ec_rtc_read_request`, `ec_rtc_read_response`, `ec_rtc_write_request`.
- `wilco_ec_rtc_read()` consumes binary fields from EC; `wilco_ec_rtc_write()` sends BCD-encoded fields and EC-specific weekday encoding.

Dependencies:
- Parent `wilco_ec_device` and `wilco_ec_mailbox()` from platform data / EC core.
- RTC core only; no alarms or offset support are implemented.

Integration role:
- Small adapter between RTC class ops and the Wilco EC legacy mailbox command set.
- Probe only allocates/registers the RTC device; the actual transport lives in the parent.

Risks:
- Write path does not explicitly initialize the `reserved` byte in `struct ec_rtc_write_request`.
- Driver trusts EC read response values until `rtc_valid_tm()` rejects them.
- No alarm, wakeup, or calibration support.

Study notes:
- Read response uses binary values, write request uses BCD values; that asymmetry is easy to miss.
- Weekday remapping is intentional because EC battery charging schedules depend on it.

## `sources/bpf-next/drivers/rtc/rtc-wm831x.c`
Purpose: RTC driver for Wolfson WM831x PMICs, with alarm support and PM-aware alarm wake handling.

Important symbols/configuration:
- `struct wm831x_rtc` ties the parent `wm831x`, the registered `rtc_device`, and software `alarm_enabled` state.
- RTC time and alarm are 32-bit second counters split across two 16-bit registers.
- `WM831X_SET_TIME_RETRIES` / `WM831X_GET_TIME_RETRIES` bound retry loops.
- `wm831x_rtc_add_randomness()` feeds RTC write-counter entropy into kernel randomness.

Dependencies:
- WM831x register/bulk accessors and IRQ mapping from the parent MFD.
- RTC core conversion helpers `rtc_time64_to_tm()` / `rtc_tm_to_time64()`.

Integration role:
- Presents the PMIC RTC as a generic RTC device and maps PM suspend/freeze behavior onto the hardware alarm enable bit.
- Registers alarm IRQ and exposes alarm wake semantics through PM callbacks.

Risks:
- `wm831x_rtc_settime()` timeout loop looks suspicious: it loops while `!(ret & WM831X_RTC_SYNC_BUSY)` but then treats `ret & WM831X_RTC_SYNC_BUSY` as timeout.
- `wm831x_rtc_readtime()` reads `WM831X_RTC_TIME_1` twice both times; if that is not a macro pair covering two words, it would be wrong, though the visible API suggests a 2-word bulk read.
- Alarm state is partly mirrored in software (`alarm_enabled`) and partly in hardware.

Study notes:
- Time validity is checked through `WM831X_RTC_VALID` before reads.
- Suspend path deliberately disables alarms unless device wakeup is allowed.

## `sources/bpf-next/drivers/rtc/rtc-wm8350.c`
Purpose: RTC/alarm driver for the Wolfson WM8350 PMIC, including wildcard-capable alarms and update/alarm IRQ handling.

Important symbols/configuration:
- Retries: `WM8350_SET_ALM_RETRIES`, `WM8350_SET_TIME_RETRIES`, `WM8350_GET_TIME_RETRIES`.
- Time is stored across four 16-bit registers; alarm across three with wildcard masks (`*_MASK` fields from included WM8350 headers).
- `wm8350_rtc_stop_alarm()` / `wm8350_rtc_start_alarm()` use control/status handshake bits.
- Alarm IRQ handler makes alarms one-shot by setting `WM8350_RTC_ALMSET` again.

Dependencies:
- WM8350 RTC/core MFD APIs and IRQ registration helpers.
- Blocked modes: probe rejects BCD mode and 12-hour mode.

Integration role:
- Full PMIC RTC implementation with second update IRQ registration, though only alarm functionality is surfaced through `rtc_class_ops`.
- Enables RTC tick in PM power management registers if firmware left it disabled.

Risks:
- Suspend logic appears inverted: if wakeup is allowed and `WM8350_RTC_ALMSTS` is set, it calls `wm8350_rtc_stop_alarm()`.
- `alrm->enabled = !(time[3] & WM8350_RTC_ALMSTS)` relies on control encoding that is not self-evident.
- Time/alarm stop-start sequences can fail after partially mutating hardware state.

Study notes:
- Alarm fields support `-1` as “match all” and encode that by writing all-bits-set masks.
- This driver mixes RTC core state with a larger embedded `wm8350->rtc` container owned by the parent device.

## `sources/bpf-next/drivers/rtc/rtc-x1205.c`
Purpose: I2C RTC driver for Xicor/Intersil X1205, including clock/alarm programming, trim inspection, and sysfs/proc diagnostics.

Important symbols/configuration:
- Register map constants split CCR, alarm, status, trim, and interrupt areas.
- `x1205_get_datetime()` and `x1205_set_datetime()` are the core helpers for both clock and alarm programming.
- Write-unlock sequence uses status-register writes for `WEL` and `RWEL`.
- Alarm enable is applied separately through `X1205_REG_INT` / `X1205_INT_AL0E`.
- Extra diagnostics: `atrim` and `dtrim` sysfs files plus `rtc proc` callback.

Dependencies:
- Raw I2C transfers, BCD helpers, RTC class ops, sysfs attribute APIs.
- Probe validates register patterns with `x1205_validate_client()` before registering.

Integration role:
- Converts a somewhat idiosyncratic NVRAM-style I2C RTC interface into Linux RTC plus readable trim metadata.
- Handles oscillator restart after power-failure detection (`X1205_SR_RTCF`).

Risks:
- Validation is strict and may reject partially initialized but otherwise recoverable parts.
- Alarm writes are slow, multi-step, and non-atomic across NVRAM write delays.
- Uses legacy `S_IRUGO` sysfs mode macros.

Study notes:
- Alarm registers reuse the same datetime helper but add compare-enable bits on fields 0-4.
- Trim reporting is observational only; no trim write path is exposed here.

## `sources/bpf-next/drivers/rtc/rtc-xgene.c`
Purpose: MMIO RTC driver for APM X-Gene SoCs with basic time/alarm support and clock-gated suspend behavior.

Important symbols/configuration:
- Key registers: `RTC_CCVR`, `RTC_CMR`, `RTC_CLR`, `RTC_CCR`, `RTC_STAT`, `RTC_EOI`.
- `struct xgene_rtc_dev` stores MMIO base, clock handle, wake/IRQ state, and registered RTC.
- Alarm enable toggles `RTC_CCR_IE` and `RTC_CCR_MASK`.
- Time and alarm are handled as raw 32-bit second counters.

Dependencies:
- Platform MMIO/IRQ APIs, common clock framework, OF match `apm,xgene-rtc`.

Integration role:
- Thin wrapper over a simple SoC RTC block.
- Probe enables the clock, turns on RTC via `RTC_CCR_EN`, registers IRQ, and exposes wakeup support.

Risks:
- `xgene_rtc_read_alarm()` does not read `RTC_CMR`; it returns epoch time and only reports enable state.
- Suspend/resume restores alarm enable state only for non-wakeup case.
- Driver stores only `range_max`, not a minimum or explicit alarm persistence semantics.

Study notes:
- `xgene_rtc_set_time()` notes a one-second delayed visibility after writing `RTC_CLR`.
- Wake and non-wake suspend paths diverge: one keeps IRQ wake armed, the other disables clock and alarm.

## `sources/bpf-next/drivers/rtc/rtc-zynqmp.c`
Purpose: RTC driver for Xilinx Zynq UltraScale+ MPSoC, with alarms, calibration offset support, and dual IRQ handling.

Important symbols/configuration:
- Register set includes set/read time, calibration read/write, current time, alarm, interrupt control, and `RTC_CTRL`.
- `struct xlnx_rtc_dev` stores alarm/sec IRQs, RTC clock, MMIO base, and calibration frequency.
- Time write uses a `+1 second` compensation because hardware latches into current-time one second later.
- Offset support is implemented through `xlnx_rtc_read_offset()` / `xlnx_rtc_set_offset()` using second-tick plus fractional-tick calibration fields.

Dependencies:
- MMIO, clock framework, OF property `"calibration"` fallback, RTC core offset APIs.
- Two named IRQs are required: `"alarm"` and `"sec"`.

Integration role:
- Provides the SoC RTC block to Linux with richer-than-basic calibration support.
- Probe preserves a pending valid boot-time alarm by checking `RTC_ALRM` vs `RTC_CUR_TM`.

Risks:
- `read_alarm()` uses `RTC_INT_MASK` to infer enabled state; naming suggests mask semantics may be easy to misread.
- Resume unconditionally re-enables alarm when wakeup is disabled, regardless of previous userspace state.
- Offset math mixes signed remainder handling with fractional-tick encoding; boundary behavior deserves careful testing.

Study notes:
- Calibration source is clock rate minus one tick, else DT property, else `RTC_CALIB_DEF`.
- Interrupt handler disables alarm interrupt after firing, enforcing one-shot behavior in software.

## `sources/bpf-next/drivers/rtc/sysfs.c`
Purpose: Core RTC sysfs interface implementation for common attributes such as time, date, wakealarm, offset, and range.

Important symbols/configuration:
- Read-only attributes: `name`, `date`, `time`, `since_epoch`, `hctosys`, `range`.
- Read-write attributes: `max_user_freq`, `wakealarm`, `offset`.
- `rtc_attr_is_visible()` hides `wakealarm`, `offset`, and `range` when the device lacks the supporting feature/ops.
- `rtc_add_groups()` / `rtc_add_group()` let RTC drivers append custom attribute groups.

Dependencies:
- RTC core APIs (`rtc_read_time`, `rtc_read_alarm`, `rtc_set_alarm`, `rtc_read_offset`, `rtc_set_offset`), generic sysfs attribute machinery.

Integration role:
- Shared subsystem glue: every RTC device gets these attributes unless filtered by visibility rules.
- `wakealarm_store()` implements relative (`+`), push (`+=`), absolute, and disable semantics centrally.

Risks:
- `wakealarm_store()` has only light protection against concurrent userspace alarm updates and explicitly notes lack of `/dev/rtcN`-style locking.
- Visibility check for offset only tests `set_offset`; a read-only offset provider would still hide the attribute.
- `range_show()` suppresses output when min/max difference is zero, not when values are semantically invalid.

Study notes:
- Wakealarm semantics assume one-shot behavior; drivers for repeating alarms must disable the hardware alarm after trigger.
- `hctosys` is compile-time-device-name based, not a runtime RTC property.

## `sources/bpf-next/drivers/rtc/test_rtc_lib.c`
Purpose: KUnit coverage for `rtc_time64_to_tm()` over long date ranges.

Important symbols/configuration:
- `advance_date()` increments a civil date using `rtc_month_days()`.
- `rtc_time64_to_tm_test_date_range()` validates daily conversions over a configurable year span starting at 1900-01-01 plus a fixed `01:02:03` offset.
- Two suites: 1,000-year normal test and 160,000-year slow test.

Dependencies:
- KUnit framework and RTC library helpers/macros like `RTC_TIMESTAMP_BEGIN_1900`.

Integration role:
- Regression test for the RTC library’s Gregorian date conversion, not for any hardware driver.
- Useful for catching leap-year and weekday rollover issues.

Risks:
- Very large-range test is slow by design.
- Coverage is one-directional; it tests `rtc_time64_to_tm()`, not inverse round-tripping.

Study notes:
- `yday` is tracked as 1-based in the helper and compared directly with `tm_yday`, so this test encodes the library’s expected convention for the converted result.

## `sources/bpf-next/drivers/s390/Makefile`
Purpose: Top-level build aggregation for S/390-specific driver directories.

Important symbols/configuration:
- `obj-y += cio/ block/ char/ crypto/ net/ scsi/ virtio/`

Dependencies:
- Kbuild directory inclusion only.

Integration role:
- Ensures the S/390 driver subtree pulls in the block layer containing DASD code discussed below.

Risks:
- No logic here; only directory composition.

Study notes:
- Useful as the entry point for understanding where S/390 driver subsystems are wired into the build.

## `sources/bpf-next/drivers/s390/block/Kconfig`
Purpose: Kconfig menu for S/390 block drivers, chiefly DASD, DCSSBLK, and SCM block.

Important symbols/configuration:
- `DCSSBLK`: modular by default, depends on `ZONE_DEVICE`, selects `FS_DAX`.
- `DASD`: default `y`, depends on `CCW && BLOCK`.
- DASD feature flags: `DASD_PROFILE`, `DASD_ECKD`, `DASD_FBA`, `DASD_DIAG`, `DASD_EER`.
- `SCM_BLOCK`: modular by default, depends on `EADM_SCH && SCM_BUS`.

Dependencies:
- S/390 architecture and CCW/block infrastructure.

Integration role:
- Governs which S/390 block driver objects are built and which optional DASD capabilities appear in `dasd.c`.

Risks:
- Several options default to built-in on S/390, so disabling pieces may expose rarely tested combinations.

Study notes:
- `DASD_EER` is a `bool` that conditionally appends code into the main DASD object, not a separate module.

## `sources/bpf-next/drivers/s390/block/Makefile`
Purpose: Kbuild object composition for S/390 block drivers.

Important symbols/configuration:
- Multi-object modules: `dasd_mod-objs`, `dasd_eckd_mod-objs`, `dasd_fba_mod-objs`, `dasd_diag_mod-objs`, `scm_block-objs`.
- `ifdef CONFIG_DASD_EER` appends `dasd_eer.o` into `dasd_mod-objs`.
- `obj-$(CONFIG_...)` ties Kconfig selections to final objects.

Dependencies:
- Kbuild and the Kconfig symbols from the same directory.

Integration role:
- Shows that `dasd.c` is only one part of the `dasd_mod.o` aggregate, alongside ioctl/proc/devmap/genhd/ERP code.
- Explains why many helpers referenced from `dasd.c` live elsewhere.

Risks:
- Build composition is configuration-sensitive; profiling/EER logic changes the main DASD object shape.

Study notes:
- Good map for locating sibling source files needed to fully understand symbols referenced from `dasd.c`.

## `sources/bpf-next/drivers/s390/block/dasd.c`
Purpose: Core S/390 DASD block driver runtime, covering device/block allocation, state transitions, request lifecycle, interrupt handling, error recovery orchestration, profiling, queue flushing, online/offline flows, and generic CCW integration.

Important symbols/configuration:
- Global state/waits: `dasd_init_waitq`, `dasd_flush_wq`, `generic_waitq`, `shutdown_waitq`.
- State machine helpers: `dasd_state_*`, `dasd_change_state()`, `dasd_set_target_state()`, `dasd_enable_device()`.
- Core structures managed here: `dasd_device`, `dasd_block`, `dasd_ccw_req`, `dasd_profile`.
- Bottom halves: `dasd_device_tasklet()`, `dasd_block_tasklet()`.
- Request APIs: `dasd_smalloc_request()`, `dasd_fmalloc_request()`, `dasd_add_request_{head,tail}()`, `dasd_start_IO()`, `dasd_term_IO()`, `dasd_cancel_req()`, `dasd_sleep_on*()`.
- Interrupt/ERP paths: `dasd_int_handler()`, `__dasd_process_erp()`, `dasd_generic_uc_handler()`.
- Block MQ integration: `do_dasd_request()`, `dasd_times_out()`, `dasd_mq_ops`, `dasd_device_operations`.
- Generic lifecycle helpers exported to discipline drivers: `dasd_generic_probe()`, `dasd_generic_set_online()`, `dasd_generic_set_offline()`, `dasd_generic_remove()`, path/space-event helpers, shutdown.

Dependencies:
- Deeply coupled to S/390 CCW infrastructure, block MQ, debugfs, async work, timers/tasklets, and many local helpers from `dasd_int.h` plus sibling compilation units.
- Discipline abstraction is central: many operations dispatch through `device->discipline`.

Integration role:
- This is the central engine beneath ECKD/FBA/DIAG DASD disciplines.
- It owns the generic device state machine, request queues, ERP transitions, debug/profiling hooks, and user-visible block device operations.

Risks:
- Concurrency is complex: mixed spinlocks, waitqueues, tasklets, workqueues, timers, and per-request callbacks.
- Safe-offline vs normal-offline paths are subtle and interruptible; races are explicitly handled with flags like `DASD_FLAG_SAFE_OFFLINE_RUNNING`.
- Error handling is multi-layered; request status transitions (`FILLED`, `QUEUED`, `IN_IO`, `NEED_ERP`, `DONE`, etc.) are easy to misuse.
- Profiling/debug paths are interleaved with fast paths and depend on optional config.
- Fast-path request retry logic around path loss, HPF errors, ESE formatting, and autoquiesce has many branch points and depends on discipline callbacks not visible here.

Study notes:
- Read this file in layers: state machine first, then request object lifecycle, then interrupt/device BH, then block BH and blk-mq integration.
- `discipline` is the main extension seam; many “generic” flows are only complete when paired with discipline-specific `check_device`, `build_cp`, `erp_action`, `start_IO`, `term_IO`, and path handlers.
- ESE support and autoquiesce handling are embedded into generic flows rather than isolated, so they affect ordinary request/error reading.
