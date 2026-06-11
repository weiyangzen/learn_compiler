# Research: sources/bpf-next/drivers/watchdog/intel_oc_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/intel_oc_wdt.c`
- Purpose/integration: ACPI-matched Intel OC watchdog driver using a single I/O register block; supports lock-aware registration and preserves already-running hardware state.
- Key symbols/dependencies: Control register packs timeout (`INTEL_OC_WDT_TOV`), enable, reload, status bits, and one-time lock; `intel_oc_wdt_setup()` inspects lock/running status and adjusts exposed capabilities by editing a per-device copy of `watchdog_info`.
- Risks/study notes: The `heartbeat` module parameter description references `WDT_HEARTBEAT`, which is not defined in this file and is a visible compile-time issue; locked-but-disabled hardware causes probe failure, while locked-and-running hardware forces `nowayout` and disables `SETTIMEOUT`; raw port I/O is used via resource start address directly.
