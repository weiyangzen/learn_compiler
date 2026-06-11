# Research: sources/bpf-next/drivers/pps/clients/Makefile

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/clients/Makefile`
Purpose: maps PPS client configs to objects. Important configuration: each client builds into its own module/object, and debug builds inherit `-DDEBUG`. Integration/risk/study notes: there is no shared client support object here; all common PPS behavior lives in `kapi.c`/`pps.c`.
