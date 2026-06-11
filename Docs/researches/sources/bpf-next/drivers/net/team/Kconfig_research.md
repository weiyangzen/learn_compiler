# Research: sources/bpf-next/drivers/net/team/Kconfig

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/team/Kconfig`
Purpose: Kconfig entrypoints for the network team driver and its pluggable transmit modes.

- Important symbols/config: `NET_TEAM` root tristate plus mode tristates `NET_TEAM_MODE_BROADCAST`, `..._ROUNDROBIN`, `..._RANDOM`, `..._ACTIVEBACKUP`, `..._LOADBALANCE`.
- Integration role: controls which mode modules are built and available for runtime `request_module("team-mode-%s")` loading from core code.
- Dependencies: all mode entries depend on `NET_TEAM`.
- Risks: help text is the only visible place explaining some mode semantics, especially load-balance’s dependence on a userspace-supplied BPF hash function.
- Study notes: the module names in help text match aliases expected by core mode loading.
