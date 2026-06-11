# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_so.c

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_so.c`
- Purpose: manages DX “views” and related screen-object/cotable bookkeeping for resources referenced from command streams.
- Important symbols: `struct vmw_view` stores immutable context/surface/cotable references, command bytes for re-creation, per-view ids/types, and binding lists; `vmw_view_func` is a non-guest-memory resource with custom create/commit behavior.
- Core behavior: committed views are added to both the pointed-to surface’s `view_list` and the owning cotable list; `vmw_view_create()` replays a saved define command, patching the current surface id; `vmw_view_destroy()` emits the matching destroy command and unlinks bookkeeping.
- Command-buffer integration: `vmw_view_add()` stages a view resource keyed by `(user_key, view_type)`; `vmw_view_remove()` stages removal; `vmw_view_commit_notify()` transitions staged resources to committed state when command submission succeeds.
- Dependencies: relies on `binding_mutex`, cotable helpers, command-buffer resource manager APIs, surface resource types, and device command ids in `vmw_view_destroy_cmds[]` / `vmw_view_cotables[]`.
- Risks/study notes: this code preserves copied define commands verbatim and mutates only ids, so ABI/layout assumptions are guarded by `BUILD_BUG_ON`s in `vmw_so_build_asserts()`; view correctness is tightly coupled to surface eviction and cotable scrubbing order.
