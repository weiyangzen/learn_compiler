# Research: sources/bpf-next/include/uapi/linux/smc.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/smc.h`
- Purpose: generic-netlink and socket-option UAPI for Shared Memory Communications (SMC-R/SMC-D) control-plane data.
- Important symbols/config: PNET table attrs/commands, generic netlink family names, many nested attribute enums for system info, link-group info, device info, stats, fallback stats, UEID/SEID tables, and socket option `SMC_LIMIT_HS`.
- Dependencies/integration: consumed by netlink management tools inspecting SMC topology, stats, and identity tables.
- Risks: attribute space is large and nested; correct type interpretation is external to the enum lists. ABI is netlink-policy-driven, so unknown attrs must be ignored safely.
- Study notes: there are effectively two families here: `SMC_PNETID` for PNET mapping and `SMC_GEN_NETLINK` for diagnostics/configuration.
