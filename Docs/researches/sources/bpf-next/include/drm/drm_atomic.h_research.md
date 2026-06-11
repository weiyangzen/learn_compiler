# Research: sources/bpf-next/include/drm/drm_atomic.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_atomic.h`
- Purpose: core KMS atomic state model. It defines the per-commit synchronization object (`struct drm_crtc_commit`), the global transaction container (`struct drm_atomic_state`), per-object old/new state arrays, private-object atomic plumbing, bridge-private state, and high-traffic access/iteration helpers.
- Important symbols: `drm_crtc_commit` tracks `flip_done`, `hw_done`, and `cleanup_done` completions plus refcounted lifetime; `drm_atomic_state` carries feature flags (`allow_modeset`, `async_update`, `duplicated`, `checked`, `plane_color_pipeline`), object arrays (`planes`, `crtcs`, `connectors`, `private_objs`, `colorops`), `fake_commit`, and `commit_work`; `drm_private_obj` / `drm_private_state_funcs` define an extensible private-object vtable.
- Dependencies: pulls in `drm_crtc.h` and `drm_util.h`, and assumes the larger DRM object model (`drm_plane`, `drm_connector`, `drm_colorop`, `drm_bridge`, modeset locks, `kref`, `completion`, workqueues, list helpers).
- Integration role: this is the main contract between DRM core, atomic helpers, and drivers. Inline getters/indexed accessors and `for_each_*_in_state` macros make the structure the canonical way to traverse commit deltas during check/commit/cleanup.
- Risks: heavy lifetime/ordering sensitivity. Callers must respect refcounting (`drm_crtc_commit_get/put`, `drm_atomic_state_get/put`), array bounds for connectors/private objects, and lock requirements around “current state” access. `__drm_atomic_get_current_plane_state()` is explicitly unsafe unless external locking guarantees correctness. Shared private objects across concurrent nonblocking commits can use-after-free unless drivers serialize via stored `drm_crtc_commit` dependencies.
- Study notes: the file documents old/new-state semantics well; read the comments around `state_to_destroy`, `allow_modeset`, and private-object lifetime carefully. The type name `__drm_connnectors_state` contains a spelling oddity that matters when grepping.
