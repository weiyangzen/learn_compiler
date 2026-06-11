# Research: sources/bpf-next/drivers/rtc/rtc-wm831x.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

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
