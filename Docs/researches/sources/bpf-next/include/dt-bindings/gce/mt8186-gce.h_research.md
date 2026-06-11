# Research: sources/bpf-next/include/dt-bindings/gce/mt8186-gce.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/gce/mt8186-gce.h`
Purpose: richer MT8186 GCE binding adding timeout defaults, full 0-7 priorities, GPR indices, subsystem IDs, large event maps, and software token definitions. Important symbols are `GCE_CPR_COUNT`, `GCE_GPR_R00..R15`, extensive `CMDQ_EVENT_*` groups for VDEC/CAM/VENC/IPE/IMG/MDP/DISP, plus `CMDQ_SYNC_TOKEN_*`, `CMDQ_TOKEN_GPR_TIMER_*`, and `CMDQ_EVENT_MAX`. Dependencies/integration: this is a full programming contract for CMDQ scripts, including synchronization primitives between threads and resource locks, not just passive event numbers. Risks/study notes: software tokens from 640+ have semantics called out in comments and some sync with secure world or MDP firmware; those values are especially ABI-sensitive.
