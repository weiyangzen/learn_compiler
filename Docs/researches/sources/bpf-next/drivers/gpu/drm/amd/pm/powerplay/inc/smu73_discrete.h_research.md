# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu73_discrete.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu73_discrete.h`
Purpose: discrete SMU7.3 table definitions, including DPM states, thermals, Gemini/liquid/VR/PLX sensor fields, scoreboards, AVFS-capable fuse data, CAC/logging, and PM status.

Important symbols/configuration: `SMU73_Discrete_DpmTable` is substantially expanded with multiple temperature limits, fan gains, I2C sensor addresses, Gemini aperture fields, and clock-stretcher/CKS tables. `SMU73_Discrete_MCArbDramTimingTableEntry` adds `TRRDS`/`TRRDL`; `SMU73_Discrete_PmFuses` adds AVFS data (`VFT_Temp`, `VFT_ATE`, `AVFS_GB`, `P2V`, `EnabledAvfsModules`); `SMU7_Discrete_Pm_Status_Table` tracks multiple thermal loops.

Dependencies/integration role: consumes `smu73.h` macros/types and supplies the generation-specific discrete firmware payload. The added sensor/I2C/Gemini fields show tighter board-platform coupling than earlier headers.

Risks: very dense thermal/platform data with many bare integer fields and sparse comments; multiple external sensor addresses/lines increase board-specific misconfiguration risk; reuse of generic `SMU7_*` typedef names in a generation-specific file complicates static analysis and grep-based auditing.

Study notes: this file is where SMU73 meaningfully diverges from older discrete layouts: more external thermal domains, AVFS fuse content, and platform-specific dual-GPU/Gemini support.
