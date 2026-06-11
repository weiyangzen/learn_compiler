# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_pptable.h

Source group: `group-001590-f28fed2328b6`
Grouped report: `Docs/researches/groups/group-001590-f28fed2328b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_pptable.h`
Purpose: defines the ATOM BIOS PowerPlay table wrapper for Vega12 and its overdrive/clock enum IDs.

Important symbols/configuration:
- `ATOM_VEGA12_ODSETTING_ID` enumerates BIOS overdrive fields such as `GFXCLKFMAX`, `UCLKFMAX`, fan limits, and `POWERPERCENTAGE`.
- `ATOM_VEGA12_PPCLOCK_ID` enumerates BIOS-visible clock domains.
- `ATOM_Vega12_POWERPLAYTABLE` packs BIOS metadata, platform caps, thermal controller type, power limits, min/max powersaving clocks, OD ranges, and embedded `PPTable_t smcPPTable`.
- `ATOM_VEGA12_TABLE_REVISION_VEGA12` gates format compatibility.

Dependencies:
- Uses ATOM/firmware scalar typedefs and `PPTable_t` from the SMU driver interface.

Integration role:
- Bridges VBIOS-provided PowerPlay data into the runtime `phm_ppt_v3_information`/SMU PPTable flow parsed in `vega12_processpptables.c`.

Risks:
- `#pragma pack(push, 1)` means layout is ABI-critical; any field drift would break BIOS parsing.
- Mixed host/firmware endianness expectations require explicit `le16_to_cpu`/`le32_to_cpu` at use sites.

Study notes:
- The embedded `smcPPTable` is the firmware-facing payload later copied into `data->smc_state_table.pp_table` and uploaded to the SMU.
- The OD settings arrays are index-addressed by the enum, not by named struct fields.
