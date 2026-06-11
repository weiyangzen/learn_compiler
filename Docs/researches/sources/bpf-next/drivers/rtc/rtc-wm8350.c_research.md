# Research: sources/bpf-next/drivers/rtc/rtc-wm8350.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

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
