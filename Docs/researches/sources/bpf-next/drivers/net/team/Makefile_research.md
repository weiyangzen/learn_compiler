# Research: sources/bpf-next/drivers/net/team/Makefile

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/team/Makefile`
Purpose: build wiring for the team subsystem.

- Important symbols/config: `team-y := team_core.o team_nl.o`; optional mode objects keyed by corresponding `CONFIG_NET_TEAM_MODE_*`.
- Integration role: core driver always bundles generic-netlink support when `CONFIG_NET_TEAM` is enabled; each mode is a separate module/object.
- Risks: none in logic, but it confirms `team_nl.c` is not optional once team core is built.
- Study notes: module split mirrors runtime mode registration in the source.
