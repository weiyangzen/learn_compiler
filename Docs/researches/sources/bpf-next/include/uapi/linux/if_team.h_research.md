# Research: sources/bpf-next/include/uapi/linux/if_team.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_team.h`
- Purpose: auto-generated generic netlink UAPI for the team driver.
- Important symbols: `TEAM_GENL_NAME`, `TEAM_GENL_VERSION`, multicast group name, attr enums for top-level/options/ports, and command enum `TEAM_CMD_*`.
- Dependencies/integration: generated from `Documentation/netlink/specs/team.yaml`; intended for YNL-aware tooling and generic netlink clients.
- Risks: auto-generated enum order is the ABI; manual edits are explicitly forbidden. String max length `TEAM_STRING_MAX_LEN` constrains option names/data handling.
- Study notes: attribute model is list-oriented: team -> option list and port list, with change notifications on `change_event`.
