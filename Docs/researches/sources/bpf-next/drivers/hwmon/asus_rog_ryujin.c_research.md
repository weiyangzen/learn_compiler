# Research: sources/bpf-next/drivers/hwmon/asus_rog_ryujin.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/asus_rog_ryujin.c`
- Purpose: HID hwmon driver for the ASUS ROG Ryujin II 360 AIO cooler; it reads coolant temp, pump/internal/controller fan speeds, and PWM duties, and allows writing duty values.
- Important symbols/config: fixed command protocol (`get_*_cmd`, `set_*_cmd`), `rog_ryujin_data` with completions for each report type, `rog_ryujin_execute_cmd()` for synchronous request/response, and `rog_ryujin_raw_event()` for parsing asynchronous HID reports into `temp_input`, `speed_input`, and `duty_input`.
- Integration/risk/study notes: integrates through HID raw events plus hwmon channels for `temp`, `fan`, and `pwm`; `late_initcall()` avoids built-in ordering issues with HID. Main risks are report ambiguity during concurrent hidraw userspace access, special zero-duty responses doubling as write acknowledgements, and no broader locking around cached state beyond completion sequencing.
