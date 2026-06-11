# Research: sources/bpf-next/include/dt-bindings/gce/mt8192-gce.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/gce/mt8192-gce.h`
Purpose: MT8192 GCE event/subsystem binding with priorities, timeout defaults, and a large hardware-event map spanning VDEC latency/core, camera, VENC, IMG1/IMG2, MDP, and display. Important symbols are `CMDQ_NO_TIMEOUT`, `CMDQ_TIMEOUT_DEFAULT`, `GCE_CPR_COUNT`, `SUBSYS_*`, and `CMDQ_EVENT_*`; the file ends at `CMDQ_MAX_HW_EVENT 512` and does not define software tokens. Dependencies/integration: command queue clients use these IDs to sequence multi-engine pipelines on MT8192. Risks/study notes: event ranges are partitioned by block but share overlapping semantic names with other SoCs; portability across MT81xx headers is low even when names look familiar.
