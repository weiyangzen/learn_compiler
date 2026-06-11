# Research: sources/bpf-next/include/dt-bindings/reset/spacemit,k3-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/spacemit,k3-resets.h`
Purpose: SpacemiT K3 reset bindings split by controller domains: `MPMU`, `APBC`, `APMU`, and `DCIU`. Important symbols use per-domain local numbering and cover both peripheral and CPU-cluster resets. Dependencies/integration: consumers must target the correct reset provider/bank; these are not a single flat namespace. Risks/study notes: identical small integers recur between domains by design, and APBC/APMU split usually tracks always-on peripheral vs application subsystem ownership.
