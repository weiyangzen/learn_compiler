# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_hwseq.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_hwseq.c`
- Purpose: implements DCN2.01-specific hw sequencing where DCN2.0 defaults are insufficient, especially plane address handling, init sequencing, MPCC manipulation, cursor/DMData programming, and DP unblank.
- Important symbols: `patch_address_for_sbs_tb_stereo()` rewrites stereo addresses for side-by-side/top-bottom 3D; `gpu_addr_to_uma()` and `plane_address_in_gpu_space_to_uma()` convert GPU addresses into UMA/MMHUB-visible addresses; `dcn201_update_plane_addr()` programs HUBP flip/address and maintains `plane_state->status`.
- Important symbols: `dcn201_init_hw()` is the main bring-up path. It initializes DCCG/clocks/link encoders, reads VM FB aperture via `read_mmhub_vm_setup()`, blanks active pipes through OPP DPG, resets DPP/MPC state, initializes HUBPs/pipe_ctxs, disconnects planes, initializes DWB/audio, and enables clock gating.
- Dependencies/integration: heavy use of `resource_pool` component vtables (`dccg`, `clk_mgr`, `timing_generator`, `hubp`, `dpp`, `mpc`, `audio`, `dio`). Relies on `dc->current_state->res_ctx.pipe_ctx[]` as mutable init scratch state.
- Risks: address conversion has debugger traps for unexpected address ranges/types; stereo address patching temporarily mutates plane state and restores it after programming; `dcn201_update_mpcc()` intentionally hardwires `mpcc_id = dpp_id` as a workaround, so MPCC allocation flexibility is intentionally constrained.
- Study notes: this file is a concrete example of how AMD DC init code sequences shared blocks: blank, lock TGs, reset DPPs/MPC, initialize HUBP/OPP associations, disconnect, unlock, then re-init timing/audio.
