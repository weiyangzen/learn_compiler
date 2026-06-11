# Research: sources/bpf-next/net/dsa/netlink.h

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/netlink.h`
- Purpose: extern declaration for the DSA rtnl link ops.
- Important symbols: `dsa_link_ops`.
- Dependencies/integration: used at module init/exit and possibly by other DSA internals.
- Risks/study notes: trivial header; useful mainly to locate the netlink entrypoint.
