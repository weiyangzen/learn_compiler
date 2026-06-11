# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu72_discrete.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu72_discrete.h`
Purpose: SMU7.2 discrete-specific packed table definitions layered on `smu72.h`, covering all DPM levels, ACPI/ULV states, MC timing/register data, fan control, scoreboards, fuses, CAC/logging, and PM status.

Important symbols/configuration: `SMIO_Pattern`/`SMIO_Table`; `SMU72_Discrete_DpmTable` as the central firmware table; structured `SMU_VoltageLevel` use in graphics/memory/UVD/ext-clock levels; added multimedia level counts (`UvdLevelCount`, `VceLevelCount`, `AcpLevelCount`, `SamuLevelCount`); clock stretcher and CKS tables embedded at the end of DPM; scoreboards for MCLK, ULV, VddGfx, TDC, package power, BAPM, ACPI; `SMU72_Discrete_PmFuses`; `SMU7_Discrete_Pm_Status_Table`.

Dependencies/integration role: depends on `smu72.h` for common controllers, voltage type, constants, and firmware-header-compatible subtables. It is the concrete binary payload presumably referenced by `SMU72_Firmware_Header::DpmTable`, `FanTable`, `PmFuseTable`, and similar offsets.

Risks: the DPM table is large and version-sensitive; mixed reuse of `SMU7_*` names inside an `smu72` file obscures which pieces are generic versus generation-specific; thermal and power-limit fields are numerous and lightly typed; changes to `SMU_VoltageLevel` semantics would cascade across almost every state struct.

Study notes: compared with `smu71_discrete.h`, SMU72 consolidates voltage handling via `SMU_VoltageLevel` and adds richer runtime/power-limit scoreboards. The PM status table is useful for understanding what the firmware accumulates over time.
