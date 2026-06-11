# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_gt_pm.c

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_gt_pm.c`
Purpose: GT-level PM selftests covering timestamp frequency sanity, suspend/resume, RC6/RPS/LLC related suites.

Important symbols/configuration:
- Local comparators `cmp_u64()` and `cmp_u32()` plus `measure_clocks()` for median-ish sampling.
- `read_timestamp()` handles generation-specific timestamp register differences and stale-read quirk on i965.
- `live_gt_clocks()` compares CS timestamp cycles against wallclock and GT clock conversion helpers.
- `live_gt_resume()` repeatedly suspends/resumes the GT and verifies RC6/LLC state restoration.
- Entrypoints: `intel_gt_pm_live_selftests()` and `intel_gt_pm_late_selftests()`; the late suite currently exposes only `live_rc6_ctx_wa`.

Dependencies:
- Uses engine regs, GT clock utilities, and external PM-related selftest modules `selftest_llc.h`, `selftest_rc6.h`, `selftest_rps.h`.

Integration role:
- Complements engine-local PM tests with GT-wide suspend/resume and clock-frequency validation.

Risks:
- `cmp_u64()` and `cmp_u32()` compare pointer addresses rather than values in the visible code, so sort-based median selection appears incorrect here too.
- `live_gt_resume()` intentionally exercises repeated suspend/resume; failures can wedge initialization state (`intel_gt_set_wedged_on_init`).

Study notes:
- The file is mostly a coordinator around GT clocking and external PM subtests.
- `live_gt_clocks()` is a clean example of translating raw CS timestamp deltas into nanoseconds and back for sanity checking.
