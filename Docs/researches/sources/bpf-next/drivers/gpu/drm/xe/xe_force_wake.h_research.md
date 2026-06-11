# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_force_wake.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_force_wake.h`
Purpose: public forcewake API plus iteration macros and scope-based RAII helpers. Important symbols: `for_each_fw_domain_masked`, `xe_force_wake_assert_held()`, `xe_force_wake_ref_has_domain()`, `struct xe_force_wake_ref`, `DEFINE_CLASS(xe_force_wake, ...)`, `xe_with_force_wake(...)`. Dependencies/integration: builds on `xe_force_wake_types.h` and Xe assertion macros; enables idiomatic scoped forcewake usage across the driver. Risks/study notes: comments explicitly discourage direct get/put when scope-based helpers fit; `xe_force_wake_ref()` and assert helpers require a single real domain, not `XE_FORCEWAKE_ALL`.
