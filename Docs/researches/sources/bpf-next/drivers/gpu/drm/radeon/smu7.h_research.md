# Research: sources/bpf-next/drivers/gpu/drm/radeon/smu7.h

Source group: `group-001798-459c34d4996e`
Grouped report: `Docs/researches/groups/group-001798-459c34d4996e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/smu7.h`
- Purpose: shared SMU7 firmware ABI definitions common to later power-management tables.
- Important symbols: level-count limits like `SMU7_MAX_LEVELS_GRAPHICS`; config masks like `SMU7_SCLK_DPM_CONFIG_MASK`; `SMU7_PIDController`; `SMU7_Firmware_Header`; `DisplayConfig` enum; firmware base `SMU7_FIRMWARE_HEADER_LOCATION`.
- Dependencies: several limits are aliases to external macros such as `SMU__NUM_SCLK_DPM_STATE`, `SMU__NUM_MCLK_DPM_LEVELS`, `SMU__NUM_PCIE_DPM_LEVELS`, not defined here.
- Integration role: base include for both discrete and fusion SMU7 table headers; standardizes header layout and controller/table sizing.
- Risks: `SMU7_CONTEXT_ID_SMC` and `SMU7_CONTEXT_ID_VBIOS` are redundantly defined twice; correctness depends on external `SMU__NUM_*` values matching firmware expectations; packed structs make ABI mismatches easy.
- Study notes: this file is the common vocabulary layer; the real per-platform payloads live in `smu7_discrete.h` and `smu7_fusion.h`.
