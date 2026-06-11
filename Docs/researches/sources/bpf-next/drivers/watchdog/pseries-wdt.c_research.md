# Research: sources/bpf-next/drivers/watchdog/pseries-wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/pseries-wdt.c`
POWER pSeries watchdog driver backed by the hypervisor `H_WATCHDOG` hypercall, with module parameters selecting timeout and expiration action (poweroff, hard restart, dump+restart). Important details are the hypercall flag encoding (`PSERIES_WDTF_OP_*`, `PSERIES_WDTF_ACTION_*`), capability query via `PSERIES_WDTQ_*`, and the assumption that watchdog number `1` is used. Risk: `watchdog_info` advertises `WDIOF_PRETIMEOUT`, but the driver exposes no pretimeout programming or notification support in its ops.
