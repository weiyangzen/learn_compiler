# Research: sources/bpf-next/drivers/rtc/rtc-tps6594.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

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
