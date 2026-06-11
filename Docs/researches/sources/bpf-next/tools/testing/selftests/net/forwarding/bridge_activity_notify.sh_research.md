# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_activity_notify.sh

Source group: `group-004641-4a7789fa2077`
Grouped report: `Docs/researches/groups/group-004641-4a7789fa2077_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_activity_notify.sh`
- Purpose: tests bridge FDB `activity_notify`, `inactive`, and `norefresh` behavior on static entries.
- Important symbols/configuration: `ALL_TESTS` has three focused cases; topology is a simple two-host bridge; `fdb_active_wait()` / `fdb_inactive_wait()` poll `bridge -d fdb get`; `LOW_AGEING_TIME` and wait helpers come from `lib.sh`.
- Dependencies: forwarding `lib.sh`; `bridge` with `activity_notify` support; `jq` for `updated` timestamp inspection; `mausezahn` via `$MZ`.
- Integration role: validates userspace-visible FDB state transitions and timestamp refresh semantics after data traffic or replace operations.
- Risks: timing-dependent due to bridge ageing and polling; exact debug output parsing may drift with iproute2 changes.
- Study notes: the interesting part is that the script distinguishes “inactive state bit”, “activity_notify enabled”, and “updated time reset” as separate kernel/user ABI surfaces.
