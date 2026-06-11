# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_cm.c

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_cm.c`
- Purpose: DCN4.01 cursor-related color-management implementation.
- Important symbols: `dpp401_set_cursor_attributes`, `dpp401_set_cursor_position`, `dpp401_set_optional_cursor_attributes`, `dpp401_program_cursor_csc`, `dpp401_set_cursor_matrix`.
- Dependencies: `dcn401_dpp.h`, shared `dpp_input_csc_matrix`, `cm_helper_program_color_matrices`, and cursor state fields in `struct dpp`.
- Integration role: supplies DCN401 cursor callbacks reused by the DCN401 and DCN42 vtables.
- Risks: `dpp401_set_cursor_matrix` ignores the caller-provided matrix and always forces bypass; mono cursor colors are hardcoded; several enums/macros at file top are unused in the visible chunk.
- Study notes: cursor CSC follows the same double-buffered A/B matrix pattern used elsewhere, toggling based on `CUR0_MATRIX_MODE_CURRENT`.
