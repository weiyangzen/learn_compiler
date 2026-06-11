# Research: sources/bpf-next/security/apparmor/resource.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/apparmor/resource.c`
Purpose: AppArmor mediation for `setrlimit` and profile-driven rlimit transitions.

Important symbols/configuration:
- `aa_map_resource()` maps policy resource indices through architecture-specific `rlim_map`.
- `aa_task_setrlimit()` enforces either same-label rlimit policy or `CAP_SYS_RESOURCE` for cross-label changes.
- `__aa_transition_rlimits()` reapplies controlled limits when a task’s label changes.
- `aa_sfs_entry_rlimit[]` exposes rlimit mask info in AppArmor’s securityfs/sysfs-style interface.

Dependencies:
- Uses AppArmor audit, capability checks, per-profile `rules->rlimits`, task labels, and kernel `struct rlimit`.
- `rlim_names.h` provides printable resource names.

Integration role:
- Connects policy-unpacked `rlimits` from `policy_unpack.c` to runtime enforcement and transition-time rebasing.

Risks:
- Bitmask uses `1 << resource`; correctness assumes `resource` is within `RLIM_NLIMITS`.
- Transition logic mutates current task signal limits directly and must stay consistent with kernel rlimit semantics, especially `RLIMIT_CPU`.

Study notes:
- Enforcement is per-profile but routed through label iteration helpers, so stacked/compound labels matter.
