# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.c

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.c`
- Purpose: base DCN4.01 DPP constructor/setup file, plus line-buffer partition helpers for both normal and SPL scaler data.
- Important symbols: `dpp401_read_state`, `dpp401_dpp_setup`, `dcn401_dpp_funcs`, `dcn401_dpp_cap`, `dpp401_construct`, `dscl401_calc_lb_num_partitions`, `dscl401_spl_calc_lb_num_partitions`.
- Dependencies: reuses DCN3 CM helpers (`dpp3_program_gamcor_lut`, `dpp3_set_pre_degam`, `dpp3_program_post_csc`, etc.), DCN35 FCNV bias/scale, and DCN401-specific cursor/scaler functions implemented in sibling files.
- Integration role: creates the DCN4.01 DPP object and wires together old CM pieces with new cursor/DSCL implementations.
- Risks: `dpp401_read_state` is explicitly unfinished; `dpp401_dpp_setup` duplicates large parts of DCN30 setup logic; gamut remap and full-bypass hooks are NULL here.
- Study notes: compared with DCN30, the format-setup path no longer force-disables cursor on 4:2:0 formats in this file.
