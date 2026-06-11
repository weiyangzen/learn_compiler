# Research: sources/bpf-next/net/mptcp/pm_netlink.c

Source group: `group-004101-358f2e1cff00`
Grouped report: `Docs/researches/groups/group-004101-358f2e1cff00_research.md`

## `sources/bpf-next/net/mptcp/pm_netlink.c`

- Purpose: generic netlink front-end for the MPTCP path manager. It parses netlink address payloads, serves PM commands like get/dump/set-flags, and emits multicast PM event notifications to userspace.
- Important symbols/configuration: `mptcp_genl_family`, `mptcp_pm_mcgrps`, `MPTCP_PM_CMD_GRP_OFFSET`, `MPTCP_PM_EV_GRP_OFFSET`, and `CONFIG_MPTCP_IPV6`-guarded IPv6 address handling. `mptcp_pm_parse_pm_addr_attr()` is the central nested-attribute parser; `mptcp_nl_fill_addr()` is the serializer.
- Dependencies: generated PM netlink definitions from `mptcp_pm_gen.h`, generic netlink helpers, and both PM backends via `mptcp_pm_nl_*` and `mptcp_userspace_pm_*`. The presence of `MPTCP_PM_ATTR_TOKEN` selects userspace-PM socket-specific behavior instead of namespace-global kernel PM behavior.
- Integration role: command handlers such as `mptcp_pm_nl_get_addr_doit()` and dump/set-flags entry points are wired into the generic netlink family; event helpers (`mptcp_event_*`) publish MPTCP lifecycle, address, subflow, and listener state to the PM event multicast group.
- Risks: payload shape varies by family and event type, so attribute omissions are fatal; event allocation uses both `GFP_KERNEL` and `GFP_ATOMIC` depending call context; `require_family=false` allows partial address keys for lookups, so callers must know which fields are meaningful.
- Study notes: follow this with `mptcp_pm_gen.h` for policy/op tables and with `pm_userspace.c` / kernel PM code to see what each command actually manipulates.
