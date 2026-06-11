# Research: sources/bpf-next/include/uapi/linux/amt.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/amt.h`
- Purpose: rtnetlink UAPI for AMT (Automatic Multicast Tunneling) virtual interfaces.
- Important symbols/configuration: mode enum `AMT_MODE_GATEWAY` / `AMT_MODE_RELAY`; link attributes `IFLA_AMT_*` for mode, ports, local/remote/discovery IPs, physical link, max tunnels.
- Dependencies/integration: intended for netlink link creation/configuration, not ioctls.
- Risks: comments show attribute semantics vary by mode; misspelled comment text (“etier”) indicates this is thin declarative UAPI and not self-validating.
- Study notes: treat it like an attribute schema layered on top of generic rtnetlink link operations.
