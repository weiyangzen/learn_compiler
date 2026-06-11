# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.h

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.h`
Purpose: Private data definitions for the CI SMU manager backend.

Important symbols/configuration:
- DPM-size constants: `SMU__NUM_SCLK_DPM_STATE`, `SMU__NUM_MCLK_DPM_LEVELS`, `SMU__NUM_LCLK_DPM_LEVELS`, `SMU__NUM_PCIE_DPM_LEVELS`.
- `struct ci_pt_defaults` stores per-board PowerTune/BAPM default parameters consumed by `ci_smumgr.c`.
- `struct ci_mc_reg_entry` and `struct ci_mc_reg_table` represent host-side memory-controller register timing tables before conversion/upload.
- `struct ci_smumgr` is the backend private state: SRAM offsets, the assembled SMU DPM table, PM fuse blob, selected defaults, MC register data, and MC register table metadata.

Dependencies:
- Includes `smu7_discrete.h`, `pp_endian.h`, and `ppatomctrl.h`, so it depends on SMU7 table types and AtomBIOS MC-reg types.

Integration role:
- Allocated as `hwmgr->smu_backend` by `ci_smu_init`; all CI backend functions read/write this state while building and pushing firmware tables.

Risks:
- Struct members mirror firmware-facing objects (`SMU7_Discrete_DpmTable`, `SMU7_Discrete_PmFuses`), so size/layout drift in included headers changes memory footprint and expectations.
- `validflag` is only 16 bits while register-array sizes come from macros elsewhere; assumptions about max register count must hold.

Study notes:
- This header is the minimal map of persistent backend state used across the large implementation file.
- When tracing a CI power-management bug, inspect how `ci_smumgr` fields are filled in `ci_process_firmware_header`, `ci_initialize_mc_reg_table`, and `ci_init_smc_table`.
