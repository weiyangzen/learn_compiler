# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_active.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_active.c`
- Purpose: selftests for `i915_active` tracking, retirement callbacks, barriers, and diagnostic printing.
- Important symbols: `struct live_active`, `__live_active_setup()`, `live_active_wait()`, `live_active_retire()`, `live_active_barrier()`, `i915_active_live_selftests()`, and `i915_active_print()`.
- Dependencies/integration: uses kernel requests across UABI engines, software fences, `i915_active` core APIs, and `igt_flush_test()` to ensure retirement/idle behavior.
- Risks/study notes: tests intentionally hold submissions behind a heap fence to validate pre-submit accounting. `i915_active_print()` inspects internal tree/barrier state while holding an active reference.
