# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_fusion.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_fusion.h`
Purpose: packed ABI header for SMU7 “fusion” parts rather than discrete GPUs, defining APU-style graphics/GIO/UVD/ext-clock/ACPI/NB DPM tables.

Important symbols/configuration: `SMU7_Fusion_GraphicsLevel`, `SMU7_Fusion_GIOLevel`, `SMU7_Fusion_UvdLevel`, `SMU7_Fusion_ExtClkLevel`, `SMU7_Fusion_ACPILevel`, `SMU7_Fusion_NbDpm`, `SMU7_Fusion_DpmTable`, and `SMU7_Fusion_GIODpmTable`. DTE constants differ materially from discrete (`SOURCES=5`, `SINKS=3`, CPU thermal entities present).

Dependencies/integration role: depends on `smu7.h` and reuses `SMU7_PIDController`/shared max-level macros. It represents a distinct platform contract where NB/GIO clocks and NB power states matter more than discrete board rails.

Risks: same `SMU7_SoftRegisters` name as in `smu7_discrete.h` but different layout/content, so include mixing would be dangerous; fusion/discrete semantics differ enough that generic code must be very careful about shared typedef names.

Study notes: this file shows how much of the SMU7 infrastructure was reused across APU and dGPU parts while swapping out the DPM domains. GIO/NB-specific structs are the key difference.
