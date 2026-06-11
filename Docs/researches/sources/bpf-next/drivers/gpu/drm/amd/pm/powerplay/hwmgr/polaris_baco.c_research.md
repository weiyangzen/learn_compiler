# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/polaris_baco.c

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/polaris_baco.c`
- Purpose: Polaris/VeGAM BACO implementation with variant-specific register scripts.
- Important symbols/configuration: standard BACO tables plus special `use_bclk_tbl_vg` and `turn_off_plls_tbl_vg` for `CHIP_VEGAM`. `polaris_baco_set_state()` branches on `hwmgr->chip_id` to choose the correct command tables before executing shared enter/exit logic.
- Dependencies: same shared BACO engine and SMU7 state helpers, but Polaris-era register header sets.
- Integration role: backend BACO transition handler for Polaris-class chips, including the VeGAM special case.
- Risks: the explicit chip-ID split shows that even closely related ASICs need different hardware scripts; applying the wrong sequence would be hazardous. Cleanup only clears BIOS scratch registers 6 and 7 here, unlike Fiji’s broader reset.
- Study notes: this file is the clearest example of data-driven ASIC divergence inside a shared implementation pattern.
