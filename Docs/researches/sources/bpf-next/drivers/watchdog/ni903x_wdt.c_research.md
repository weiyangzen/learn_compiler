# Research: sources/bpf-next/drivers/watchdog/ni903x_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/ni903x_wdt.c`
ACPI-based National Instruments watchdog using raw I/O ports discovered by walking `_CRS`, then programming seed/counter/control bytes directly. Core logic is `ni903x_wdd_set_timeout()` converting seconds to a 24-bit counter with `NIWD_PERIOD_NS`, `ni903x_start()`/`ni903x_wdd_ping()`, and `ni903x_wdd_get_timeleft()` using the capture-counter bit before reading three counter bytes. Integration is old-style platform + ACPI + explicit register/unregister, with the main study point being its low-level I/O-resource parsing and bytewise hardware interface.
