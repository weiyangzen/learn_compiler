# Research: sources/bpf-next/drivers/rtc/rtc-starfire.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-starfire.c`
- Purpose/integration: built-in RTC reader for Starfire systems using OpenBoot PROM evaluation rather than local hardware registers.
- Key symbols/deps: `starfire_get_time()` constructs an OBP Forth command string and asks firmware for `unix-gettod`; only `.read_time` is exposed.
- Risks/study notes: no set-time/alarm support and complete dependence on firmware behavior; this is a thin compatibility shim rather than a normal hardware driver.
