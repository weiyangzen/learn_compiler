# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_surface.c

Source group: `group-001387-0a0babbd6141`
Grouped report: `Docs/researches/groups/group-001387-0a0babbd6141_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_surface.c`
Purpose: lifecycle and utility code for `dc_plane_state` plus small refcounted alloc/free helpers for color objects (`dc_gamma`, `dc_transfer_func`, `dc_3dlut`).

Important symbols/configuration:
- `dc_plane_construct()` initializes default plane color pipeline state: identity gamma, bypass transfer/shaper/blend functions, cleared 3D LUT state, premultiplied alpha enabled.
- `dc_create_plane_state()` allocates with `kvzalloc_obj(..., GFP_ATOMIC)` and initializes `kref`.
- `dc_plane_get_status()` is the main runtime query path. It validates `plane_state->ctx->dc`, clears pending status or histogram state based on `dc_plane_status_update_flags`, forces `dc_exit_ips_for_hw_access(dc)`, then asks HW (`dc->hwss.update_pending_status`, `dpp->funcs->dpp_cm_hist_read`) to refresh software-visible plane status.
- `dc_plane_get_pipe_mask()` walks `dc_state->res_ctx.pipe_ctx[]` and ORs `hubp->inst` bits for all pipes using the target plane.
- `dc_plane_force_dcc_and_tiling_disable()` iterates all current pipes and calls `hwss.clear_surface_dcc_and_tiling` when available.
- `dc_plane_copy_config()` memcpy-copies the whole `dc_plane_state` but preserves destination `refcount`.

Dependencies:
- Public interface/types from `dc.h`; private core objects from `core_types.h`, `transform.h`, `dpp.h`, `dc_plane_priv.h`.
- Linux memory/refcount helpers: `kvzalloc_obj`, `kvfree`, `kref_*`.
- Hardware access goes through `dc->hwss` and `dpp->funcs`.

Integration role:
- This is the thin ownership/default-state layer sitting between DRM/DM plane management and the core `pipe_ctx`/HWSS pipeline.
- It relies on `dc.h`’s object layouts matching the raw-copy assumptions in `dc_plane_copy_config()`.

Risks:
- `dc_plane_copy_config()` shallow-copies embedded state wholesale; any future pointer-owning members in `dc_plane_state` would become dangerous unless explicitly preserved or refcounted.
- `dc_plane_force_dcc_and_tiling_disable()` calls the HW hook for every pipe, not just matching planes; correctness depends on the hook filtering by `plane_state`.
- `dc_plane_get_status()` has implicit power-state behavior via `dc_exit_ips_for_hw_access()`, so “read status” is not a passive operation.

Study notes:
- The file assumes `dc_plane_state` mostly owns value-type fields, not heap pointers.
- The plane status flow is “clear cached bits first, then read HW back into the same object”.
