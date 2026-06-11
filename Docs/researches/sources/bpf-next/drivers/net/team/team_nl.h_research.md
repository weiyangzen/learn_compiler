# Research: sources/bpf-next/drivers/net/team/team_nl.h

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/team/team_nl.h`
Purpose: generated declarations for the team generic-netlink policy and handler entry points.

- Important symbols: extern declarations for the policy arrays and `team_nl_ops`, plus prototypes for `team_nl_*_doit`.
- Dependencies: same generated schema lineage as `team_nl.c`, plus `uapi/linux/if_team.h`.
- Integration role: lets `team_core.c` include generated netlink metadata without duplicating declarations.
- Risks: generated header must stay in sync with generated C and UAPI enum space.
- Study notes: nothing mode-specific lives here.
