# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn301/dcn301_hubbub.c

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn301/dcn301_hubbub.c`
- Purpose: minimal DCN301 constructor/dispatch file. It does not implement new algorithms; it selects an operation table by composing older DCN2.x/DCN3.0 helpers.
- Important symbols/configuration: `hubbub301_funcs` binds mostly inherited functions (`hubbub2_*`, `hubbub21_*`, `hubbub3_*`, `hubbub1_*`). `hubbub301_construct()` installs ctx/register tables, sets `debug_test_index_pstate = 0xB`, and hard-codes `detile_buf_size = 184 * 1024`.
- Dependencies: includes `dcn301_hubbub.h`, `dm_services.h`, `reg_helper.h`; relies heavily on external helpers rather than local code.
- Integration role: variant-specific glue layer for DCN301 ASICs, mainly choosing which inherited HUBBUB behaviors are valid.
- Risks/study notes: duplicated `REG`/`CTX`/`FN` macro blocks are visible hygiene debt but functionally inert here. The detile buffer size constant is a key tuning input for DCC/request sizing in inherited logic.
