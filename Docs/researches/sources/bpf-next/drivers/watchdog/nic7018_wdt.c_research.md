# Research: sources/bpf-next/drivers/watchdog/nic7018_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/nic7018_wdt.c`
National Instruments NIC7018 watchdog driver over I/O ports, using an unlock register, coarse timeout quantization, and a watchdog-core interface. The interesting part is `nic7018_get_config()`: requested seconds are mapped onto one of two hardware periods/dividers, then `nic7018_timeout()` computes the actual effective timeout that is written back to `wdd->timeout`. Risk is semantic mismatch between requested and actual timeout due to quantization; consumers must treat returned timeout as authoritative.
