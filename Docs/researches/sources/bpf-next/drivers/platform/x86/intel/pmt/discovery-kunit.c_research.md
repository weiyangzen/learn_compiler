# Research: sources/bpf-next/drivers/platform/x86/intel/pmt/discovery-kunit.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmt/discovery-kunit.c`
Purpose: KUnit smoke/integration test for PMT discovery API `intel_pmt_get_regions_by_feature()`.

Important symbols/configuration:
- `PMT_FEATURE_COUNT` derived from `FEATURE_MAX + 1`.
- `test_intel_pmt_get_regions_by_feature()`: iterates all valid feature IDs, fetches region groups, logs details, validates nonzero GUIDs and non-null mapped addresses, and releases groups via `intel_pmt_put_feature_group()`.

Dependencies:
- Uses exported PMT discovery feature API and feature-name tables from `<linux/intel_pmt_features.h>`.
- Requires `CONFIG_INTEL_PMT_KUNIT_TEST`.

Integration role:
- Regression coverage for discovery metadata enumeration, not for PMC directly.
- Useful for validating PMT region plumbing that PMC telemetry ultimately relies on.

Risks:
- Assertions like `KUNIT_ASSERT_GE(..., 0)` on unsigned fields are tautological and do not add real coverage.
- This is environment-dependent: absence of PMT features only warns, so the suite is more diagnostic than strict.

Study notes:
- The test is best read as an enumeration/visibility probe rather than deep semantic validation.
- It exercises release discipline with `intel_pmt_put_feature_group()`, which matters for PMT discovery API consumers.
