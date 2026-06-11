# Research: sources/bpf-next/drivers/rtc/rtc-wilco-ec.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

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
