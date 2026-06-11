# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/selftest_guc_multi_lrc.c

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/selftest_guc_multi_lrc.c`
- Purpose: tests GuC submission with parallel/multi-LRC parent contexts across engine classes.
- Important symbols/config: `multi_lrc_create_parent()` groups sibling engines of one class; `multi_lrc_nop_request()` creates parent plus child requests and marks the final child with `I915_FENCE_FLAG_SUBMIT_PARALLEL`; runner is `intel_guc_multi_lrc_live_selftests()`.
- Dependencies/integration: uses engine enumeration, parallel context creation APIs, request submission/waiting, and GT idling checks; skips compute/render classes due to unsupported breadcrumb handshake.
- Risks/study notes: `logical_sort()` assumes logical masks can totally order sibling engines; test only covers basic submission/idle behavior, not deeper ordering/failure cases of parallel contexts.
