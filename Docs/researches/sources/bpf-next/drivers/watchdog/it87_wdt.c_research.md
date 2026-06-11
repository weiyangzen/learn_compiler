# Research: sources/bpf-next/drivers/watchdog/it87_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/it87_wdt.c`
- Purpose/integration: Modern watchdog-core driver for many IT87xx Super-I/O families, with DMI quirks and dynamic chip capability detection.
- Key symbols/dependencies: Discovery is through Super-I/O `CHIPID/CHIPREV`; `_wdt_update_timeout()` selects seconds vs minutes and writes `WDTCFG/WDTVALLSB/WDTVALMSB`; `wdt_set_timeout()` rounds large timeouts to minute granularity.
- Risks/study notes: Hardware coverage is wide but model behavior is table-free and encoded in switch statements plus chip-specific special cases; restart/bootstatus are limited, but firmware-left-running state is detected and preserved; DMI quirking can reroute watchdog output through `PWRGD`.
