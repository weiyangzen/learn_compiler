# Research: sources/bpf-next/drivers/gpu/drm/ttm/tests/ttm_mock_manager.c

Source group: `group-001816-9a60c4ebf8a1`
Grouped report: `Docs/researches/groups/group-001816-9a60c4ebf8a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/tests/ttm_mock_manager.c`
Implements a GPU-buddy-backed mock resource manager plus intentionally failing “bad” and “busy” managers. Core symbols are `ttm_mock_manager_alloc()` / `free()`, the `ttm_mock_manager_funcs` table, and init/fini routines that register managers with `ttm_set_driver_manager()` and toggle `ttm_resource_manager_set_used()`. It integrates directly with `ttm_bo_validate` tests; notable risks are deliberate simplifications (`compatible = true`, no-op bad-manager free) and `ttm_mock_manager_fini()` returning early on `evict_all` failure, which leaves the manager registered.
