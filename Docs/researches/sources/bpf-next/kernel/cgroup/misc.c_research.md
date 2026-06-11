# Research: sources/bpf-next/kernel/cgroup/misc.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/cgroup/misc.c`
- Purpose: generic “misc” resource controller for a small fixed enum of platform-specific resources such as SEV/TDX identifiers.
- Important symbols/configuration: resource name table `misc_res_name[]` gated by Kconfig, global root `root_cg`, host capacities `misc_res_capacity[]`, exported APIs `misc_cg_set_capacity()`, `misc_cg_try_charge()`, `misc_cg_uncharge()`, accounting helpers for watermark/events, interface files `max/current/peak/capacity/events/events.local`, subsystem `misc_cgrp_subsys`.
- Dependencies: cgroup core CSS allocation, atomic64 counters, `misc_cgroup.h`, file notifications, compile-time feature flags (`CONFIG_KVM_AMD_SEV`, `CONFIG_INTEL_TDX_HOST`).
- Integration role: lets kernel subsystems publish total machine capacity, then hierarchically charge per-cgroup usage and expose user-visible counters and limit-hit events.
- Risks: resource inventory is compile-time sparse; writes are lockless and intentionally racy with charging; events differ on v1 vs v2 depending on `CGRP_ROOT_PIDS_LOCAL_EVENTS`-style root flags; `root_cg.max` can exceed actual capacity, so enforcement depends on both configured max and host capacity.
- Study notes: this is a strict hierarchical “limits” controller with simple additive accounting, not page-counter-style protection.
