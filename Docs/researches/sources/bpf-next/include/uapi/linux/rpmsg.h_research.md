# Research: sources/bpf-next/include/uapi/linux/rpmsg.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/rpmsg.h`
- Purpose: character-device ioctl ABI for RPMsg endpoint/service management.
- Important symbols/config: `struct rpmsg_endpoint_info`, wildcard `RPMSG_ADDR_ANY`, and ioctls for create/destroy endpoint/device plus flow-control state.
- Dependencies/integration: uses `_IO*` ioctl encoding; integrates with rpmsg char devices exposed to user space.
- Risks: one comment has a typo (“rmpsg”); `RPMSG_SET_INCOMING_FLOWCONTROL` uses `_IOR`, so callers must follow driver semantics rather than assume write direction from the name.
- Study notes: endpoint creation is name/src/dst driven; lifetime is explicit through destroy/release ioctls.
