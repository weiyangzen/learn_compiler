# Research: sources/bpf-next/drivers/rtc/rtc-hid-sensor-time.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-hid-sensor-time.c`
Purpose: exposes a HID sensor time source as a read-only RTC by requesting a sensor-hub report and reconstructing `struct rtc_time`. Important symbols: fixed usage-address table `hid_time_addresses[]`, sample assembly in `hid_time_capture_sample()`, synchronization through `completion comp_last_time`, and report validation in `hid_time_parse_report()`. Dependencies/integration: HID sensor hub callbacks, IIO HID namespace, RTC core, platform device provided by the HID sensor framework. Risks/study notes: `read_time()` can block up to 6 seconds waiting for a report; the driver requires all date/time fields to live in one HID report with narrow unit/size assumptions; there is no set-time or alarm path.
