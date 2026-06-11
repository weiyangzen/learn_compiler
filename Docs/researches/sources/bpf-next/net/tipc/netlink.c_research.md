# Research: sources/bpf-next/net/tipc/netlink.c

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/netlink.c`
- Purpose: registers the TIPC generic-netlink v2 family and centralizes attribute policies and op dispatch tables.
- Important symbols/config: `tipc_nl_policy[]` top-level nesting rules; per-subsystem policies (`tipc_nl_net_policy`, `tipc_nl_link_policy`, `tipc_nl_node_policy`, etc.); `tipc_genl_v2_ops[]`; global `tipc_genl_family`.
- Dependencies/integration: includes nearly every management-facing subsystem (`socket`, `name_table`, `bearer`, `link`, `node`, `net`, `udp_media`). This is the userspace control plane entrypoint.
- Risks: the policy tables define the management ABI; many ops opt into `GENL_DONT_VALIDATE_*`, so handler code must perform its own strict validation; optional ops are compiled behind `CONFIG_TIPC_MEDIA_UDP` and `CONFIG_TIPC_CRYPTO`.
- Study notes: compare this file with `netlink_compat.c` to see how modern and legacy control paths converge on the same backend handlers.
