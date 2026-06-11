# Research: sources/bpf-next/drivers/infiniband/core/iwpm_util.h

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/iwpm_util.h`
- Purpose: declarations and shared constants for the iWARP port-mapper helper layer.
- Important symbols/configuration: timeout/retry constants `IWPM_NL_TIMEOUT`, `IWPM_MAPINFO_SKB_COUNT`, PID sentinel values, registration flags, structs `iwpm_nlmsg_request`, `iwpm_mapping_info`, `iwpm_remote_info`, `iwpm_admin_data`, inline `iwpm_validate_nlmsg_attr()`.
- Dependencies: netlink, RDMA portmap UAPI, kernel sync primitives, sockaddr storage.
- Integration role: private header used by `iwpm_msg.c` and `iwpm_util.c`; it defines the in-kernel bookkeeping objects behind the netlink protocol.
- Risks: registration flags are bitmask-style and callers must use them consistently. Comments promise some semantics that depend on external callers rather than type enforcement.
- Study notes: the API surface is synchronous from the caller’s perspective, but most operations are backed by async netlink request objects tracked here.
