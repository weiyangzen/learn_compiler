# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_ppsmc.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_ppsmc.h`
Purpose: command and status protocol definition for the SMU/SMC interface used by SMU7-family powerplay code.

Important symbols/configuration: result codes (`PPSMC_Result_*`), system/state/thermal/fan flags, huge command ID table (`PPSMC_MSG_*`), event-status bits, and message/result typedefs (`PPSMC_Msg`, `PPSMC_Result`). Commands cover DPM enable/disable, power gating, UVD/VCE/ACP/SAMU states, logging, AVFS, CU power gating, DRAM address handoff, secure register access, and more.

Dependencies/integration role: independent packed protocol header included by `smu7_common.h`. It is the control-plane counterpart to the packed DPM/fuse tables: tables describe state, message IDs trigger firmware actions.

Risks: this is effectively an ABI spec encoded as macros; duplicate or misused numeric IDs would be catastrophic; command namespace is large and flat; some message constants use `uint32_t` while most use `uint16_t`, which is easy to overlook; no enum typing or grouping enforcement exists.

Study notes: start with command families by numeric ranges rather than reading linearly. The presence of AVFS, DRAM logging, CU PG, and BACO messages helps identify which later table fields have matching runtime control paths.
