# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/fiji_baco.c

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/fiji_baco.c`
- Purpose: Fiji-specific BACO sequence definitions and state switch entrypoint.
- Important symbols/configuration: same pattern as CI, but with Fiji-specific `clk_req_b_tbl`, different PLL/power sequencing, and a more extensive `clean_baco_tbl` wiping BIOS scratch registers `0..15`.
- Dependencies: same shared BACO engine and SMU7 state helpers, but with Fiji-era register header sets.
- Integration role: PowerPlay backend hook for Fiji BACO transitions.
- Risks: as with other BACO files, success depends on exact register scripts and wait conditions. The broader scratch-register cleanup implies stronger assumptions about firmware/boot state restoration.
- Study notes: compare `enter_baco_tbl` and `exit_baco_tbl` against CI to see how ASIC revisions changed required clock and isolation sequencing.
