# Research: sources/bpf-next/drivers/net/team/team_nl.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/team/team_nl.c`
Purpose: auto-generated generic-netlink policy and op table for the team family, derived from `Documentation/netlink/specs/team.yaml`.

- Important symbols: `team_attr_option_nl_policy`, `team_item_option_nl_policy`, `team_nl_policy`, and `team_nl_ops`.
- Dependencies: generic netlink, netlink attribute policy macros, `uapi/linux/if_team.h`, and the handler functions implemented in `team_core.c`.
- Integration role: centralizes policy/dispatch metadata consumed by `team_core.c`’s `team_nl_family`.
- Risks: marked generated; manual edits would be overwritten. Validation is `GENL_DONT_VALIDATE_STRICT` for all ops, so semantic checks are deferred to core handler code.
- Study notes: this file defines only schema/dispatch tables, not business logic.
