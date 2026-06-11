# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn201/dcn201_hubbub.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn201/dcn201_hubbub.c`
- Purpose: lightweight DCN2.01 HUBBUB specialization.
- Important symbols: `hubbub201_program_watermarks` only programs urgent and pstate watermarks, omitting stutter watermark programming; `hubbub201_funcs` disables VM init callbacks (`NULL`) and reuses most DCN2 behavior.
- Dependencies: builds on DCN20 types/functions and DCN1 watermark helpers.
- Integration role: variant constructor/function table for a cut-down HUBBUB feature set.
- Risks/study notes: omission of stutter watermark programming is the main behavioral difference and likely reflects hardware or product constraints.
