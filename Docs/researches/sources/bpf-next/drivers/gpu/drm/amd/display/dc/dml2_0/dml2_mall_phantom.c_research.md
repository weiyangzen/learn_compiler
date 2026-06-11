# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_mall_phantom.c

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_mall_phantom.c`
- Purpose: implements SubVP/MALL phantom-pipe policy for DC state mutation, including candidate selection, phantom stream/plane creation, removal, and static schedulability checks.
- Important symbols: `dml2_helper_calculate_num_ways_for_subvp`, `dml2_svp_add_phantom_pipe_to_dc_state`, `dml2_svp_remove_all_phantom_pipes`, `dml2_svp_validate_static_schedulability`, plus helpers for pipe merging, free-pipe counting, SubVP/VBLANK/DRR scheduling, and phantom timing construction.
- Dependencies: heavy use of `dml2_context->config` knobs (`mall_cfg`, `svp_pstate` delays/margins, callback table), `dc_state`/`pipe_ctx` topology, DML outputs like `SubViewportLinesNeededInMALL[]`, and DML getters such as `dml_get_vstartup_calculated`.
- Integration role: this is the policy bridge between DML-calculated SubVP requirements and actual DC resource graph edits; it adds temporary phantom resources before validation/programming and removes them later.
- Risks: visible arithmetic/logic sharp edges include a suspicious ternary assignment that writes `mblk_width` while computing `mblk_height`, a comment/code mismatch in `full_vp_width_blk_aligned`, a hardcoded `free_pipes = 2` in `assign_subvp_pipe`, and multiple time calculations stored in `int16_t`/`uint16_t`, which can overflow on long frame times.
- Study notes: most safety relies on callback correctness and pipe graph invariants (`top_pipe`, `bottom_pipe`, `prev_odm_pipe`); schedulability logic is static and conservative, not a runtime simulator.
