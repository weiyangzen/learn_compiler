# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.c

Source group: `group-001424-2f8fc7a53c29`
Grouped report: `Docs/researches/groups/group-001424-2f8fc7a53c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.c`
- Purpose: DCN3.0 HUBP evolves the DCN2 path with RGBEA/stereo-alpha address handling, newer tiling/DCC programming, DMData VM deadlines, richer state dump support, and updated init/setup wiring.
- Important symbols: `hubp3_program_surface_flip_and_addr`, `hubp3_program_tiling`, `hubp3_dcc_control[_sienna_cichlid]`, `hubp3_program_surface_config`, `hubp3_program_deadline`, `hubp3_read_state`, `hubp3_read_reg_state`, `hubp3_setup`, and `dcn30_hubp_funcs`.
- Dependencies/integration: directly reuses DCN20/DCN21 helpers (`hubp2_*`, `hubp21_program_requestor`, `hubp1_*`) while targeting the larger DCN2-style register struct. `hubp3_read_reg_state` is effectively a raw register snapshot facility for debugging/validation.
- Risks/study notes: flip programming now supports `PLN_ADDR_TYPE_RGBEA` and stereo alpha planes, so address-field pairing is more complex; immediate flips skip VMID programming; DCC control semantics changed from boolean independent-64B blocks to explicit block-size fields, which is easy to mishandle when comparing against older generations.
