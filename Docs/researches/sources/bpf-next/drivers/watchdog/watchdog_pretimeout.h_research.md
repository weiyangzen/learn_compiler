# Research: sources/bpf-next/drivers/watchdog/watchdog_pretimeout.h

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/watchdog_pretimeout.h`
- Purpose: public internal header for pretimeout governor support, including compile-time stubs when the feature is disabled.
- Important symbols/config: `struct watchdog_governor`, `WATCHDOG_GOV_NAME_MAXLEN`, conditional APIs under `CONFIG_WATCHDOG_PRETIMEOUT_GOV`, and compile-time default governor name selection via `CONFIG_WATCHDOG_PRETIMEOUT_DEFAULT_GOV_*`.
- Dependencies/integration: included by both core device code and governor implementation code; controls whether sysfs governor attributes in `watchdog_dev.c` are meaningful.
- Risks: when governor support is off, helper stubs return `-EINVAL` or no-op, so callers must tolerate that; default governor macro is only defined for configured variants shown here.
- Study notes: this header is the switchboard for feature presence; read it before following pretimeout code paths.
