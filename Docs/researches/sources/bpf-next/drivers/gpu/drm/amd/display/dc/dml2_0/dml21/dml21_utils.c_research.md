# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_utils.c

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_utils.c`
- Support utilities for DML2.1 wrapper execution: mapping between DML and DC identifiers, pipe lookup, DC pipe programming, phantom stream/plane management, MALL accounting, and FAMS2 programming extraction.
- Important symbols:
  - Mapping/lookup: `dml21_helper_find_dml_pipe_idx_by_stream_id`, `dml21_find_dml_pipe_idx_by_plane_id`, `dml21_get_plane_id`, `find_valid_pipe_idx_for_stream_index`, `find_pipe_regs_idx`.
  - Pipe programming: `dml21_find_dc_pipes_for_plane`, `dml21_program_dc_pipe`, `dml21_pipe_populate_global_sync`.
  - Phantom handling: `dml21_handle_phantom_streams_planes`, plus local `dml21_add_phantom_stream/plane`.
  - FAMS2 and plane-format helpers: `dml21_build_fams2_programming`, `dml21_is_plane1_enabled`.
- Dependencies are callback-heavy: most work is delegated through `dml_ctx->config.callbacks` and `svp_pstate.callbacks`, so this file glues DML programming to live DC objects rather than computing policy itself.
- Integration role: after DML2.1 produces programming, this file is what materializes it into `pipe_ctx`, `bw_ctx`, phantom topology, and DMUB FAMS2 payloads.
- Risks:
  - Plane IDs are packed as `(stream_index << 16) | plane_index`; that is simple but bakes in width assumptions.
  - `dml21_is_plane1_enabled` infers two-plane formats via enum range comparison, which is compact but brittle if enum ordering changes.
  - Phantom plane creation copies many fields from main planes/streams and mutates a subset; any newly added DC fields are easy to forget here.
  - `dml21_map_hw_resources` marks all mapping entries valid unconditionally, even when source mapping slots may be unset.
- Study note: follow `dml21_program_dc_pipe` to see exactly which DML outputs become HUBP regs, DET sizing, unbounded request state, p-state mode, and MALL size accounting.
