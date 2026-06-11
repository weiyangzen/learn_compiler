# Research: sources/bpf-next/drivers/watchdog/retu_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/retu_wdt.c`
- Purpose/integration: watchdog-core driver for Nokia Retu MFD where hardware cannot be disabled, so kernel may self-feed it using delayed work when userspace is not actively managing it.
- Key symbols/config: `retu_wdt_ping_enable()` writes max timer then schedules `ping_work` at half period; `start()` stops background feeding and programs requested timeout; `stop()` re-enables background feeding instead of truly disabling hardware.
- Risks/study notes: semantics of “stop” are virtual rather than hardware-real; `nowayout` controls whether fallback self-feeding is ever started after probe; useful to study as a pattern for non-disablable watchdogs wrapped to fit watchdog core expectations.
