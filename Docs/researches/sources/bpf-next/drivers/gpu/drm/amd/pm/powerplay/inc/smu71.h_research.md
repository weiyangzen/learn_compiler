# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu71.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu71.h`
- Purpose: Iceland/SMU71-specific extension of the SMU7 interface with scoreboard structures, soft-register layout, firmware header offsets, CAC tables, and variant constants.
- Important symbols: `SMU71_*` level/count macros, `SMU71_PIDController`, `SMU7_LocalDpmScoreboard`, `SMU7_VoltageScoreboard`, `SMU7_PCIeLinkSpeedScoreboard`, `SMU7_PowerScoreboard`, `SMU7_ThermalScoreboard`, `SMU71_SoftRegisters`, `SMU71_Firmware_Header`, and `SMU7_Local_Cac_Table`.
- Dependencies: conditionally packs only when not building SMC microcode; defines many macros that `smu7.h` expects. Also depends on `SMU__NUM_LCLK_DPM_LEVELS`, which is not defined in this file, so another variant/header must provide it.
- Integration role: describes the in-memory firmware data structures and live scoreboards the host/SMC code share for SMU71-class parts.
- Risks: heavy conditional compilation (`SMU__DGPU_ONLY`, `SMU__VARIANT__ICELAND`, `SMC_MICROCODE`) means layout can change by build context; function pointers embedded in `SMU7_LocalDpmScoreboard` are notable firmware-side implementation hooks and not host-safe serialized data; unresolved macro dependencies make this header fragile if included standalone.
