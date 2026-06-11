# Research: sources/bpf-next/include/uapi/regulator/regulator.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/regulator/regulator.h`
Userspace regulator event UAPI: event bit masks, `reg_genl_event`, generic netlink attribute/command enums, and family/group naming constants. Purpose is event notification rather than configuration, with warnings explicitly grouped by `REGULATOR_EVENT_WARN_MASK`. Integration role is a small netlink-facing ABI for regulator state changes; risks are bitwise OR combinations requiring careful consumer decoding and fixed-size `reg_name[32]` truncation/identity assumptions.
