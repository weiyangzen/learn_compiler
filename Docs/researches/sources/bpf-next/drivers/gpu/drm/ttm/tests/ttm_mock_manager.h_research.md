# Research: sources/bpf-next/drivers/gpu/drm/ttm/tests/ttm_mock_manager.h

Source group: `group-001816-9a60c4ebf8a1`
Grouped report: `Docs/researches/groups/group-001816-9a60c4ebf8a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/tests/ttm_mock_manager.h`
Defines the mock-manager test structs and public setup/teardown APIs. `struct ttm_mock_manager` wraps `ttm_resource_manager` plus `gpu_buddy`, page size, and mutex, while `struct ttm_mock_resource` adds block tracking and allocation flags. Its integration role is to expose the fake manager ABI to tests; study note: it is intentionally minimal and mirrors only the fields exercised by the allocator path.
