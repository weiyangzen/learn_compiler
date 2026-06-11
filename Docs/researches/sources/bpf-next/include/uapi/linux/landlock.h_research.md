# Research: sources/bpf-next/include/uapi/linux/landlock.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/landlock.h`
- Purpose: userspace ABI for Landlock sandboxing: ruleset creation, rule addition, and self-restriction semantics.
- Important symbols: `struct landlock_ruleset_attr`, `LANDLOCK_CREATE_RULESET_*`, `LANDLOCK_RESTRICT_SELF_*`, `enum landlock_rule_type`, `landlock_path_beneath_attr`, `landlock_net_port_attr`, filesystem access bits `LANDLOCK_ACCESS_FS_*`, network bits `LANDLOCK_ACCESS_NET_*`, scope bits `LANDLOCK_SCOPE_*`.
- Dependencies/configuration: only depends on fixed-width types, but the ABI is versioned semantically through syscall flags and the documented “since ABI version N” comments.
- Integration role: policy-building userspace uses these bitmasks and structs with the Landlock syscalls to build per-process file/network/IPC confinement.
- Risks: semantics are intentionally subtle. `LANDLOCK_ACCESS_FS_REFER` is denied by default for historical reasons; several rights exist only from later ABI versions; some syscall families remain intentionally unrestricted. Logging flags also affect audit noise and cross-thread behavior.
- Study notes: the large comments are part of the spec, especially for reparenting, logging, and scope behavior. Treat them as normative when interpreting access-denied outcomes like `EACCES` vs `EXDEV`.
