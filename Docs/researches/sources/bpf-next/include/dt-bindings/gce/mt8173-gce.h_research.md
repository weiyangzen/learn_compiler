# Research: sources/bpf-next/include/dt-bindings/gce/mt8173-gce.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/gce/mt8173-gce.h`
Purpose: compact GCE binding for MT8173 with only low/high priority, a few subsystem IDs, and display-focused event numbers. Important symbols are display SOF/EOF/underrun events and mutex stream EOF events. Dependencies/integration: used by MediaTek CMDQ clients on this SoC to synchronize display command execution. Risks/study notes: much smaller feature surface than later SoCs; consumers cannot assume the richer token/GPR model from newer headers exists here.
