# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/core_types.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/core_types.h`
- The core topology/state model for the display stack. It defines resource pools, pipe/stream/plane linkage, bandwidth context storage, update flags, resource allocation bookkeeping, and the top-level mutable context `struct dc_state`.
- Important symbols: `struct resource_funcs`, `struct resource_pool`, `struct stream_resource`, `struct plane_resource`, `struct pipe_ctx`, `struct resource_context`, `struct bw_context`, `struct dc_state`, and `struct memory_qos`. `pipe_ctx` is the key per-pipe nexus holding stream/plane resources, DML/DML2 programming data, update flags, clock/pll/link config, ODM chains, and cursor/visual-confirm state.
- Integration/risk notes: this header is the structural hub tying together nearly every hardware abstraction (`hubp`, `dpp`, `opp`, `tg`, `dsc`, `audio`, `dccg`, `clk_mgr`, `hubbub`, DMUB, DML2). Risks are size/complexity, pervasive pointer coupling, stack-unsuitable subobjects noted in comments, and correctness hazards when `update_flags`, link-encoder assignment state, or block-sequence buffers are not kept synchronized.
