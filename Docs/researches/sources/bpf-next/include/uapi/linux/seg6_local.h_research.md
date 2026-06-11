# Research: sources/bpf-next/include/uapi/linux/seg6_local.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/seg6_local.h`
- Purpose: route attribute/action definitions for SRv6 local processing behaviors.
- Important symbols/config: top-level attribute enum `SEG6_LOCAL_*`, behavior IDs `SEG6_LOCAL_ACTION_*`, BPF program attribute enum, counter attribute enum, and flavor attribute/operation enums.
- Dependencies/integration: used with rtnetlink route configuration for local SRv6 endpoints and behaviors.
- Risks: actions are numeric ABI and must remain stable; behavior-specific required attributes are not encoded here, so userspace must know which combos are valid.
- Study notes: `END*` behavior family plus optional flavors/counters are the main conceptual grouping.
