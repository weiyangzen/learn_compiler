# Research: sources/bpf-next/drivers/watchdog/ep93xx_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/ep93xx_wdt.c`
- Purpose: Cirrus EP93xx watchdog driver for a hardware watchdog with extremely short real heartbeat, relying on watchdog core auto-ping support.
- Key symbols/config: params `nowayout`, `timeout`; magic write values `0xaaaa` (start), `0xaa55` (stop), `0x5555` (ping); `max_hw_heartbeat_ms = 200`.
- Dependencies/integration: platform MMIO driver; probe reads watchdog register for bootstatus and informational flag `(val & 0x08)` about nCS1 disable.
- Risks/study notes: exposed userspace timeout defaults to `30s`, but hardware heartbeat is only `200ms`, so watchdog core must service it frequently; there is no `set_timeout` op because hardware timeout is effectively fixed and bridged in software.
