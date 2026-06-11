# Research: sources/bpf-next/drivers/gpu/drm/ttm/tests/ttm_kunit_helpers.h

Source group: `group-001816-9a60c4ebf8a1`
Grouped report: `Docs/researches/groups/group-001816-9a60c4ebf8a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/tests/ttm_kunit_helpers.h`
Header for the KUnit helper layer. It defines private mock placement IDs `TTM_PL_MOCK1` / `TTM_PL_MOCK2`, the `ttm_test_devices` bundle, and the exported helper prototypes and mock `ttm_device_funcs`. Integration role is straightforward: every test file includes this as the canonical factory API; study note is that the mock mem-type constants become part of the local test ABI for manager and eviction tests.
