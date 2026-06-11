# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_state.c

Source group: `group-001386-634ae94bfc2a`
Grouped report: `Docs/researches/groups/group-001386-634ae94bfc2a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_state.c`

- Purpose: ownership, copy, mutation, and phantom/SubVP bookkeeping for `struct dc_state`.
- Important symbols/configuration: lifecycle (`dc_state_create`, `dc_state_copy`, `dc_state_create_copy`, `dc_state_release`), stream/plane mutators (`dc_state_add_stream`, `dc_state_remove_stream`, `dc_state_add_plane`, `dc_state_remove_plane`, bulk variants), phantom helpers (`dc_state_create_phantom_stream/plane`, add/remove/release functions), and SubVP metadata accessors (`dc_state_get_stream_subvp_type`, cursor-limit setters/getters).
- Dependencies: interacts directly with `dc_stream_*`, `dc_plane_state_*`, resource-topology helpers from `dc_resource.c`, `link_enc_cfg_init`, and optionally DML2 (`dml2_create`, `dml2_copy`, `dml2_destroy`) under `CONFIG_DRM_AMD_DC_FP`.
- Integration role: this is the mutable state container used for validation and commit planning. It owns retained references to streams/planes, preserves hardware-topology snapshots in `res_ctx`, and coordinates phantom stream/plane lifecycles used by SubVP workflows.
- Copying details: `dc_state_copy_internal` does a raw struct copy and then fixes embedded `pipe_ctx` topology pointers by re-pointing them into the destination array. It also retains all referenced streams, planes, and tracked phantoms. DML2 contexts are copied separately so the raw memcpy does not become the final owner model.
- Risks: the broad `memcpy(dst_state, src_state, sizeof(struct dc_state))` pattern means pointer fixup correctness is essential. Stream/plane arrays are manually trimmed on removal, so index/order stability matters. Phantom tracking is separate from stream membership; forgetting to untrack/release causes leaks or duplicate ownership.
- Study notes: start with `dc_state_add_stream`/`remove_stream` and `dc_state_add_plane`/`remove_plane`, then read the phantom helpers. The fallback logic in `dc_state_add_plane` is important: it first tries normal append, then frees MPC slices, then reduces ODM slices to make room.
