# Research: sources/bpf-next/drivers/rtc/rtc-88pm860x.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-88pm860x.c`
- Purpose: RTC driver for Marvell 88PM860x PMICs, also using a base register plus running counter scheme.
- Important symbols: `pm860x_rtc_info`; time/alarm ops; `rtc_update_handler`; optional `calibrate_vrtc_work`; `pm860x_rtc_dt_init`; `pm860x_rtc_ops`.
- Dependencies/config: uses PM860x MFD register helpers, threaded IRQs, optional OF parsing, and the compile-time `VRTC_CALIBRATION` block.
- Integration role: registers the RTC, programs page-address indirection for base registers, enables XO mode, and optionally runs periodic VRTC measurement/calibration work.
- Risks/study notes: calibration is asynchronous delayed work touching PMIC measurement and misc registers; it is featureful but broad in side effects. Like the PM80x driver, most low-level reads/writes do not check IO failures, and `set_alarm` directly writes an absolute tick delta without extra validity/range handling.
