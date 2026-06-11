# Research: sources/bpf-next/include/dt-bindings/power/r8a774e1-sysc.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/r8a774e1-sysc.h`
Purpose: Renesas R8A774E1 SYSC domain indices. Important symbols: full CA57 and CA53 clusters, `A3VP/A3VC`, `3DG_A`..`3DG_E`, `A2VC1`, `ALWAYS_ON`. Dependencies: none. Integration: DTS uses these indices to express fine-grained R-Car H3/M3 power relationships. Risks/study: several 3D GPU slices exist; ordering and gaps matter.
