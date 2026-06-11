# Research: sources/bpf-next/include/dt-bindings/reset/mt2701-resets.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt2701-resets.h`
Purpose: MT2701 reset IDs across INFRACFG, PERICFG, TOPRGU, HIFSYS, ETHSYS, and G3DSYS. Important symbols: grouped subsystem reset enums for each controller. Dependencies: none. Integration: DTS reset references must match the provider block to the right sub-namespace. Risks/study: very common MediaTek pattern of many local reset domains in one header.
