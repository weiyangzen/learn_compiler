# Research: sources/bpf-next/drivers/pps/kc.h

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/kc.h`
Purpose: header exposing kernel-consumer helpers or stubs. Important symbols: real declarations under `CONFIG_NTP_PPS`, inline `-EOPNOTSUPP`/no-op stubs otherwise. Integration/risk/study notes: this keeps caller code simple and makes `NTP_PPS` a build-time feature switch rather than a runtime branch everywhere.
