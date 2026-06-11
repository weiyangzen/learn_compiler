# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/selftest_guc.c

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/selftest_guc.c`
- Purpose: live selftests for GuC submission behavior: CTB scrubbing after dropped G2H messages, guc_id stealing after exhaustion, and fast async error responses.
- Important symbols/config: helpers `request_add_spin()` and `nop_user_request()`; tests `intel_guc_scrub_ctbs`, `intel_guc_steal_guc_ids`, `intel_guc_fast_request`; exported runner `intel_guc_live_selftests()`.
- Dependencies/integration: relies on runtime PM, `igt_spinner`, request/context creation, `intel_gt_handle_error`, `intel_guc_send_nb`, and `intel_gt_live_subtests`; only runs when GT is not wedged and GuC submission is enabled.
- Risks/study notes: heavily timing-sensitive (`HZ`, `msleep(500)`, `FAST_RESPONSE_TIMEOUT_MS`); intentionally toggles fault-injection style fields on contexts (`drop_schedule_enable`, etc.); the guc_id test temporarily forces `num_guc_ids = 512`, so it validates stealing logic rather than production-scale exhaustion.
