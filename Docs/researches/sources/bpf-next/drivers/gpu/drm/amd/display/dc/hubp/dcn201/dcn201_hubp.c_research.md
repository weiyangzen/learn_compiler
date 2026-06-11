# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn201/dcn201_hubp.c

Source group: `group-001424-2f8fc7a53c29`
Grouped report: `Docs/researches/groups/group-001424-2f8fc7a53c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn201/dcn201_hubp.c`
- Purpose: DCN2.01 variant with a narrower feature set than full DCN2.0; it mixes DCN1 and DCN2 helpers and customizes requestor programming to skip PTE-related fields.
- Important symbols: `hubp201_program_surface_config`, `hubp201_program_requestor`, `hubp201_setup`, `dcn201_hubp_funcs`, and `dcn201_hubp_construct`.
- Dependencies/integration: borrows most behavior from `hubp1_*` and `hubp2_*`; notable reuse includes DCN2 DMData/triple-buffer helpers while keeping DCN1 flip, blank, cursor position, and clear-tiling paths.
- Risks/study notes: this file is mostly composition glue, so the main thing to study is which generation’s helper each function pointer selects; `hubp201_program_surface_config` intentionally omits rotation programming, and `hubp201_program_requestor` programs only 5 fields in each request-size register block.
