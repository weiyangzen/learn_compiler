# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_context.c

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_context.c`
Purpose: live selftests for context sizing, active-context lifetime, and remote context activity tracking.

Important symbols/configuration:
- `request_sync()` submits and waits while keeping timeline locking explicit.
- `context_sync()` waits all requests on a context timeline and flushes active barriers.
- `__live_context_size()` poisons the trailing page of a context image and checks for overwrite after context switches.
- `__live_active_context()` verifies contexts remain active until idle-barrier processing completes.
- `__live_remote_context()` checks that remote context image operations do not break idle-barrier accounting.
- Exported entry: `intel_context_live_selftests()`.

Dependencies:
- Uses engine PM, heartbeat properties, timelines, kernel/context request creation, active tracking, `igt_flush_test`, and mock/selftest infrastructure.

Integration role:
- Validates subtle context-lifetime rules that submission backends depend on: state image size accounting, deferred unpin via idle barriers, and remote fence interactions.

Risks:
- Tests are timing-sensitive (`HZ/10`, `HZ/5`) and backend-specific; some are skipped for GuC because the idle-barrier model differs.
- `live_context_size()` temporarily mutates `engine->context_size` and `default_state`; failures around restore would be disruptive, though the code restores them on the normal path.

Study notes:
- `__live_active_context()` documents the driver’s context-unpin contract well.
- `__live_remote_context()` is useful for understanding `intel_context_prepare_remote_request()` side effects on `ce->active`.
