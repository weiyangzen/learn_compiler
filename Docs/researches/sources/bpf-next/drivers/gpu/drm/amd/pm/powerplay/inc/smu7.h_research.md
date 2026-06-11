# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7.h`
- Purpose: SMU7-era common firmware/interface definitions: DPM limits, VR config encoding, PID controller, firmware header, and display config enums.
- Important symbols: `SMU7_MAX_LEVELS_*`, `SMU7_PIDController`, `SMU7_Firmware_Header`, `SMU7_FIRMWARE_HEADER_LOCATION`, VR config masks/shifts, and `DisplayConfig`.
- Dependencies: relies on macros such as `SMU__NUM_SCLK_DPM_STATE`, `SMU__NUM_MCLK_DPM_LEVELS`, `SMU__NUM_LCLK_DPM_LEVELS`, `SMU__NUM_PCIE_DPM_LEVELS` that are defined in variant-specific headers like `smu71.h`.
- Integration role: supplies shared constants/layouts used by multiple SMU7-family implementations and firmware image parsers.
- Risks: duplicated `SMU7_CONTEXT_ID_*` defines are harmless but noisy; cross-header dependence on variant macros means inclusion order and family matching matter; firmware-header offsets are raw ABI values and must match the binary image exactly.
