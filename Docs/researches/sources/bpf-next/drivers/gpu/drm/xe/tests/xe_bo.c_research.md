# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_bo.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_bo.c`
- Purpose: live KUnit coverage for BO CCS migration, eviction/restore, and shrinker behavior.
- Important symbols: `ccs_test_migrate()`, `evict_test_run_tile()`, `shrink_test_run_device()`, `xe_ccs_migrate_kunit`, `xe_bo_evict_kunit`, `xe_bo_shrink_kunit`.
- Dependencies: real `xe_bo`, `xe_migrate`, `xe_vm`, TTM, fences, PM runtime, and live PCI device parameter generation.
- Integration role: validates end-to-end BO residency transitions and data/CCS integrity on real hardware, including multi-tile/dgfx-specific paths.
- Risks: long-running and stateful; relies on runtime PM, GT resets, eviction/restore correctness, and large memory pressure. Some cleanup is manual and error-path heavy.
- Study notes: three separate concerns are covered here: flat CCS persistence across migration, full-kernel/user BO eviction/restore, and system-memory pressure/shrinker preservation.
