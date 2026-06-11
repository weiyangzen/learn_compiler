# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/opp.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/opp.h`
- Purpose: interface for Output Pixel Processor functions such as formatter, dithering, pattern generation, stereo, and register-state readback.
- Important symbols: clamping and bit-depth-reduction structs, regamma/gamma helper structs, `output_pixel_processor`, `opp_grph_csc_adjustment`, `oppbuf_params`, and `opp_funcs`.
- Dependencies/integration: includes `hw_shared.h`, `dc_hw_types.h`, `transform.h`, `mpc.h`; OPP consumes MPC output and feeds OPTC/stream encoders.
- Risks/study notes: bitfield-packed `bit_depth_reduction_params.flags` mirrors hardware fields and is easy to misuse; `mpcc_disconnect_pending[MAX_PIPES]` shows OPP also tracks topology transitions, not just pixel formatting; several gamma helper structs imply substantial software preprocessing before register writes.
