# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/tonga_ppsmc.h

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/tonga_ppsmc.h`
Purpose: Tonga/SMU7-era SMC protocol definition: message IDs, result codes, state flags, thermal/fan constants, and event bits.

Important symbols/configuration:
- Large `PPSMC_MSG_*` namespace covers DPM control, power gating, thermal/fan actions, PCIe, UVD/VCE/ACP/SAMU, ucode loading, DRAM logging, telemetry, etc.
- `PPSMC_Result_*` and `PPSMC_isERROR` define response handling.
- Bitflags such as `PPSMC_SYSTEMFLAG_*`, `PPSMC_DPM2FLAGS_*`, and `PPSMC_STATEFLAG_*` configure SMC behavior.
- `PPSMC_DISPLAY_WATERMARK_LOW/HIGH` and `FDO_MODE_*` are referenced by DPM/fan tables.

Dependencies:
- Standalone protocol header; intended for code that already has SMU7 table definitions.

Integration role:
- Drivers send these numeric messages to firmware registers and interpret response/event bits.
- Many message IDs are used by backend code such as `ci_smumgr.c` for freeze/unfreeze and feature control.

Risks:
- Very large flat message space increases risk of ASIC-family drift or wrong-header reuse.
- There are duplicated numeric values in the Trinity-specific section (`0x122`/`0x123`/`0x124` reused with different names), so context matters.
- Protocol is numeric-only; misuse is easy without matching firmware documentation.

Study notes:
- This is the command vocabulary for SMU7-class parts.
- When reading backend code, map message constants here to the actual firmware side effects.
