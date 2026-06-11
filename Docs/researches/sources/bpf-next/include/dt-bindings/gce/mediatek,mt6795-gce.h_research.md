# Research: sources/bpf-next/include/dt-bindings/gce/mediatek,mt6795-gce.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/gce/mediatek,mt6795-gce.h`
Purpose: MediaTek MT6795 GCE binding constants for thread priorities, subsystem IDs, and hardware event numbers. Important symbols are `CMDQ_THR_PRIO_*`, `SUBSYS_*`, and many `CMDQ_EVENT_*` IDs for MDP, display, ISP/camera, and JPEG encode/decode completion points. Dependencies/integration: CMDQ/GCE drivers and DT clients use these IDs when constructing command streams and waiting on hardware events. Risks/study notes: event numbers are firmware/hardware ABI; sparse ranges imply multiple engine blocks, and misusing an event ID would stall or incorrectly trigger command sequencing.
