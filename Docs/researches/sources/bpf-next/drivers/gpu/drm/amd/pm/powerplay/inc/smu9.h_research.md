# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu9.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu9.h`
Purpose: compact SMU9 common header for firmware feature-bit definitions, workload masks, ULV client masks, and a firmware status scratch-register layout.

Important symbols/configuration: `FEATURE_*_BIT` / `FFEATURE_*_MASK` definitions for DPM, AVFS, thermal, fan, LED, EDC, PCC, etc.; workload bit definitions; ULV client masks; `FwStatus_t` bitfield struct mapping current/target levels for several clocks (`GFXCLK`, `UVD`, `VCE`, `LCLK`, `MP0CLK`, `UCLK`, `SOCCLK`, `DCEFCLK`).

Dependencies/integration role: standalone SMU9 protocol/config header, analogous in spirit to SMU7 feature and scratch-register macros but much more compact and feature-bit oriented.

Risks: one mask macro is inconsistent (`FEATURE_FAST_PPT_MASK` references `FAST_PPT_BIT`, which is not defined in the visible file); C bitfields in `FwStatus_t` are compiler/layout-sensitive, though packing is enabled; feature count assumptions are hard-coded at 32.

Study notes: the visible SMU9 interface is more abstract than SMU7’s bulky packed tables. It looks like later generations moved more policy behind firmware-managed feature bits and scratch status rather than exposing large host-defined DPM structs.
