# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ci_baco.c

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ci_baco.c`
- Purpose: CI-family BACO entry/exit implementation using hardcoded register command tables.
- Important symbols/configuration: static `baco_cmd_entry` arrays describe GPIO masking, FB request rejection, BCLK switching, PLL shutdown, and enter/exit sequences. `ci_baco_set_state()` selects the sequence based on `enum BACO_STATE`.
- Dependencies: relies on `common_baco` execution helpers, `smu7_baco_get_state()`, `pp_hwmgr`, and many generated register/mask headers for GMC/BIF/DCE/SMU/GFX blocks.
- Integration role: backend hook for CI-class hardware when PowerPlay asks to change BACO state.
- Risks: these sequences are pure magic-number hardware scripts; register order and wait conditions are critical. Error handling is coarse: any failed sub-sequence collapses to `-EINVAL`.
- Study notes: compare with `fiji_baco.c` and `polaris_baco.c` to see how BACO support is largely table-driven, with per-ASIC differences isolated to the command arrays.
