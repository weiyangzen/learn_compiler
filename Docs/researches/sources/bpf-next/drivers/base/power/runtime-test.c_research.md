# Research: sources/bpf-next/drivers/base/power/runtime-test.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/power/runtime-test.c`
- Purpose: KUnit tests for runtime PM edge semantics and return codes.
- Important symbols/config: tests cover refcount depth (`pm_runtime_depth_test`), already-suspended behavior, idle behavior, disabled-runtime-PM behavior, runtime-error handling, and a common probe-active sequence. Uses `kunit_device_register()`.
- Dependencies/integration: exercises the runtime PM core through public APIs like `pm_runtime_enable()`, `pm_runtime_get_sync()`, `pm_runtime_put_sync()`, `pm_runtime_idle()`, `pm_request_*()`, `pm_runtime_set_active()`, and `pm_runtime_set_suspended()`.
- Risks: test expectations encode subtle API contracts, especially non-error positive returns like `1` for “already active/suspended” and `-EACCES`/`-EINVAL` behavior when disabled or in error state.
- Study notes: this is a good behavioral spec for runtime PM callers; read it when reasoning about what the PM core promises to drivers.
