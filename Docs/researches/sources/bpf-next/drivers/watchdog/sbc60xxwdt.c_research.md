# Research: sources/bpf-next/drivers/watchdog/sbc60xxwdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sbc60xxwdt.c`
- Purpose/integration: miscdevice watchdog for SBC60xx boards where kernel-side timer pings a 1-second hardware watchdog, while userspace only refreshes a software heartbeat deadline.
- Key symbols/config: module params `wdt_start`, `wdt_stop`, `timeout`, `nowayout`; `wdt_timer_ping()` reads from `wdt_start` port every `HZ/4+1` while `next_heartbeat` has not expired; reboot notifier disables watchdog on shutdown.
- Risks/study notes: because hardware is refreshed in-kernel, watchdog effectiveness depends on both timer scheduling and userspace heartbeat policy; stop port `0x45` may already be reserved by system timer and is specially handled.
