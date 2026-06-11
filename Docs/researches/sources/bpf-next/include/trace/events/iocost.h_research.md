# Research: sources/bpf-next/include/trace/events/iocost.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/iocost.h`
- Purpose: traces blk-iocost controller state transitions, in-use weight changes, virtual rate adjustments, and debt forgiveness.
- Important symbols: event classes `iocost_iocg_state` and `iocg_inuse_update`, plus `iocost_ioc_vrate_adj` and `iocost_iocg_forgive_debt`; device/cgroup names are materialized as strings.
- Dependencies/integration: relies on `struct ioc`, `ioc_now`, and `ioc_gq`, plus helpers like `ioc_name()`. Risk/study note: most fields are controller-internal virtual time/accounting state, so interpretation requires the iocost scheduling model.
