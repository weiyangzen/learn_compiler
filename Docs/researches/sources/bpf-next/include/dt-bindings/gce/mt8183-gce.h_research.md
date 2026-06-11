# Research: sources/bpf-next/include/dt-bindings/gce/mt8183-gce.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/gce/mt8183-gce.h`
Purpose: MT8183 GCE binding with timeout sentinel, subsystem map, and extensive event catalog across display, MDP, ISP, camera, IPU, JPEG, and VENC. Important symbols include `CMDQ_NO_TIMEOUT`, `CMDQ_THR_PRIO_*`, `SUBSYS_*`, and `CMDQ_EVENT_*` ranges; there are no software token definitions in this header. Dependencies/integration: CMDQ clients encode waits/triggers against these event IDs and address subsystem IDs when generating register operations. Risks/study notes: spelling glitches in a few event names (`ULSE`) indicate raw upstream naming should be preserved; event IDs are dense but not contiguous by function.
