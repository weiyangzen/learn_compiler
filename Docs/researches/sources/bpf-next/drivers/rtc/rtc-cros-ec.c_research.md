# Research: sources/bpf-next/drivers/rtc/rtc-cros-ec.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-cros-ec.c`
- Purpose: ChromeOS EC-backed RTC driver that proxies time/alarm operations through EC host commands and consumes RTC events from the EC notifier chain.
- Important symbols/config: host-command helpers `cros_ec_rtc_get()`/`cros_ec_rtc_set()`, relative-alarm translation around `EC_CMD_RTC_GET/SET_ALARM`, `saved_alarm` for disable/reenable flows, and notifier-driven `cros_ec_rtc_event()`.
- Dependencies/integration/risk notes: tightly coupled to ChromeOS EC protocol/device objects and their event notifier chain; probe probes alarm-window capability by trying a 48-hour alarm and reducing `alarm_offset_max` if EC returns `-EINVAL`; alarm enabling/disabling is software-mediated rather than a local interrupt mask, so EC semantics dominate behavior.
