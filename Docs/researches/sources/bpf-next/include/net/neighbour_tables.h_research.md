# Research: sources/bpf-next/include/net/neighbour_tables.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/neighbour_tables.h`
Purpose: shared numeric identifiers for neighbor tables. Important symbols are `NEIGH_ARP_TABLE`, `NEIGH_ND_TABLE`, `NEIGH_NR_TABLES`, and pseudo-table `NEIGH_LINK_TABLE`. Dependencies/integration are minimal: this is an index contract used by neighbor-table infrastructure. Study note: no behavior here, just stable enum values.
