# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu75.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu75.h`
Purpose: common SMU7.5 header continuing the SMU74 model, with updated firmware header sections, power-sharing support, and optional SCKS-related definitions.

Important symbols/configuration: `SMU75_MAX_LEVELS_*`, `SMU75_PIDController`, local DPM scoreboard with `EnableModeSwitchRLCNotification` and optional `ScksClampMode`, packed `SMU_VoltageLevel`, `SMU75_SoftRegisters`, `SMU75_Firmware_Header` with additional AVFS/power-sharing sections, `VFT_TABLE_t` with optional `ScksCell`, `Power_Sharing_t`, and the same VR/clock-stretcher/AVFS support macros.

Dependencies/integration role: base include for `smu75_discrete.h`. Conditional `SMU__FIRMWARE_SCKS_PRESENT__1` affects layout, so the shared header is part of the firmware/driver ABI contract, not just a convenience include.

Risks: conditional fields inside packed structs are especially dangerous for ABI compatibility; one macro is suspiciously inconsistent (`FEATURE_FAST_PPT_MASK` uses `FAST_PPT_BIT`, not `FEATURE_FAST_PPT_BIT` as named elsewhere); many fields have minimal documentation beyond generation knowledge.

Study notes: SMU75 mostly refines SMU74 rather than redesigning it. The notable additions are SCKS hooks and explicit power-sharing table support in the firmware header.
