# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_kunit_helpers.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_kunit_helpers.c`
- Purpose: common helper layer for allocating fake/live `xe_device` instances for KUnit.
- Important symbols: `xe_kunit_helper_alloc_xe_device()`, `xe_kunit_helper_xe_device_test_init()`, `xe_kunit_helper_xe_device_live_test_init()`, action wrapper `put_xe_pm_runtime`.
- Dependencies: DRM KUnit alloc helpers, fake PCI init, runtime PM, `test->priv` management.
- Integration role: standardizes test fixture creation and cleanup across many suites.
- Risks: `xe_kunit_helper_xe_device_test_init()` temporarily reuses `test->priv` to pass fake-data config, then restores it with a KUnit action; tests that mutate `priv` must understand that pattern.
- Study notes: live tests expect `test->param_value` to already be a real `xe_device *`, unlike fake-device tests.
