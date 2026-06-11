# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn30/dcn30_hubbub.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn30/dcn30_hubbub.c`
- Purpose: DCN3 HUBBUB specialization with updated DCC swizzle/compression logic, watermark propagation helpers, pstate-force control, and register-state reads for DET/compbuf blocks.
- Important symbols: `hubbub3_program_watermarks` reuses DCN21 watermark helpers but relaxes self-refresh writes unless lowering or disabling stutter; `hubbub3_get_dcc_compression_cap` exposes richer `dcc_controls`; `hubbub3_force_wm_propagate_to_pipes`, `hubbub3_force_pstate_change_control`, and `hubbub3_init_watermarks` are operational helpers.
- Dependencies: depends on DCN20 base struct, DCN21 watermark routines, VMID setup, and register helpers.
- Integration role: HUBBUB backend for DCN3-class hardware with larger detile buffer (`184 KB`) and expanded DCC capability reporting.
- Risks/study notes: DCC logic adds more swizzle modes and output flags, so this file is the key place to compare compression capability changes across generations; self-refresh control is only written conditionally in `program_watermarks`, unlike earlier generations.
