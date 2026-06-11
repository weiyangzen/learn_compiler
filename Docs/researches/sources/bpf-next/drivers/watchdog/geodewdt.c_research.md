# Research: sources/bpf-next/drivers/watchdog/geodewdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/geodewdt.c`
- Purpose: AMD Geode GX/LX watchdog using CS5535/CS5536 MFGPT timer hardware, exposed through misc `/dev/watchdog`.
- Key symbols/config: params `timeout`, `nowayout`; timer setup through `cs5535_mfgpt_*` helpers; flags `WDT_FLAGS_OPEN` and `WDT_FLAGS_ORPHAN`; comparator 2 reset event drives reboot.
- Dependencies/integration: synthetic platform device plus platform driver probe; no watchdog core usage; heartbeat limited to `1..131s`.
- Risks/study notes: close semantics can orphan an armed watchdog across file closes/module refs; open path module-ref handling differs when reopening after orphan state; timeout programming is direct timer comparator programming, not abstracted through watchdog core.
