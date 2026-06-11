# Research: sources/bpf-next/tools/cgroup/iocost_monitor.py

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/cgroup/iocost_monitor.py`
- Purpose: drgn-based live monitor for blk-iocost device and per-cgroup state.
- Important symbols: `BlkgIterator`, `IocStat`, `IocgStat`, regex filtering, and kernel symbol reads like `blkcg_root`, `blkcg_policy_iocost`, `IOC_RUNNING`, `VTIME_PER_SEC`.
- Dependencies/integration: requires drgn plus a kernel with iocost symbols/types available. It walks radix trees and kernel linked lists directly and prints either table output or line-delimited JSON objects.
- Risks/study notes: tightly coupled to kernel internal layouts and symbol names, so it is version-fragile by design. Good study target for how tooling reads controller state unavailable through stable userspace APIs.
