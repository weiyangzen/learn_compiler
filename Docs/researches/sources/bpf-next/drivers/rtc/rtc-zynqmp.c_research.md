# Research: sources/bpf-next/drivers/rtc/rtc-zynqmp.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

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
