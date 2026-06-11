# Research: sources/bpf-next/include/uapi/linux/sched/types.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/sched/types.h`
- Purpose: extensible scheduling-attribute struct for `sched_setattr/getattr`.
- Important symbols/config: `struct sched_attr`, size constants `SCHED_ATTR_SIZE_VER0/VER1`.
- Dependencies/integration: complements policy/flag constants from `sched.h`; encapsulates normal, RT, deadline, and utilization-clamp fields in one ABI.
- Risks: forward/backward compatibility depends on correct `size`; later fields may be absent on older kernels. `sched_util_min/max` use `-1` reset semantics despite unsigned storage expectations at API boundary.
- Study notes: good example of Linux size-versioned syscall structs.
