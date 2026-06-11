# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu72.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu72.h`
Purpose: common SMU7.2 header defining cross-cutting constants, firmware header layout, PID/hysteresis/scoreboard types, voltage abstractions, power telemetry structs, clock-gating masks, VR config encoding, and clock-stretcher/CKS tables.

Important symbols/configuration: dimension macros (`SMU__NUM_*`, `SMU72_MAX_LEVELS_*`), `SMU72_PIDController`, `SMU7_LocalDpmScoreboard`, `SMU7_VoltageScoreboard`, `SMU7_PowerScoreboard`, `SMU7_ThermalScoreboard`, `SMU72_SoftRegisters`, `SMU72_Firmware_Header`, `DisplayConfig`, clock-gating bitmasks, `VRCONF_*`, and stretcher structs `SMU_ClockStretcherDataTable` / `SMU_CKS_LOOKUPTable`.

Dependencies/integration role: standalone type/macro base consumed by `smu72_discrete.h`. Firmware header offsets (`SoftRegisters`, `DpmTable`, `FanTable`, etc.) make this an ABI map for locating binary tables inside the SMU image.

Risks: packed layouts plus embedded function pointers in scoreboards make host/firmware separation delicate; typo-like field names such as `sparesasfsdfd` suggest long-lived legacy ABI; several masks/shifts are hand-maintained and vulnerable to copy/paste errors; `FEATURE_*`-style config is spread across unrelated macros rather than enums.

Study notes: this file is the generation baseline. Compare it against `smu73.h`/`smu74.h`/`smu75.h` to see the transition from structured per-rail voltages to packed voltage encodings and later AVFS additions.
