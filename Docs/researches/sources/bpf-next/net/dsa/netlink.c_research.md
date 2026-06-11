# Research: sources/bpf-next/net/dsa/netlink.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/netlink.c`
- Purpose: RTNL link-kind support for DSA-specific link attributes.
- Important symbols: `dsa_link_ops`, `dsa_changelink`, `dsa_fill_info`, `dsa_policy`.
- Dependencies/integration: uses `IFLA_DSA_CONDUIT` to report/change which conduit a DSA user netdev uses, delegating the real work to `dsa_user_change_conduit`.
- Risks/study notes: validation is intentionally minimal here; only the ifindex lookup is checked locally, so policy/error detail comes from lower layers.
