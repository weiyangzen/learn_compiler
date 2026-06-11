# Research: sources/bpf-next/include/uapi/linux/devlink.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/devlink.h`
Purpose: very large generic-netlink ABI for network device management: device instances, ports, resources, eswitch, params, regions, health reporters, traps, rates, linecards, selftests, reload, and more. Important symbols: family names, `enum devlink_command`, huge `enum devlink_attr`, many supporting enums (`devlink_port_flavour`, `devlink_param_cmode`, `devlink_trap_action`, `devlink_reload_action`, etc.), flag macros built with `_BITUL`, and nested attribute schemas for rates, port functions, resources, and selftests. Dependencies/integration: includes `linux/const.h`; this is the authoritative userspace ABI for `devlink` tooling and driver netlink implementations. Risks/study notes: command and attribute ordering is explicitly ABI-frozen in multiple places, many attributes are “dynamic” or nested with driver-specific interpretation, and the header mixes old aliases/obsolete names with current interfaces, so userspace must key off documented commands/attrs rather than heuristics.
