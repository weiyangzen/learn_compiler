# Research: sources/bpf-next/drivers/pps/clients/pps-ktimer.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/clients/pps-ktimer.c`
Purpose: synthetic PPS source for testing that emits one assert event per second from a kernel timer. Important symbols: global `pps`, `ktimer`, `pps_ktimer_event()`, and static `pps_ktimer_info`. Dependencies/integration: trivial user of PPS core registration and `pps_event()`. Risks/study notes: it is explicitly a debug/test source, not precise timing hardware; only assert edges are generated.
