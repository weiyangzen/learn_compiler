# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_managed_test.c

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_managed_test.c`
- Purpose: verifies DRM managed-resource action semantics, specifically explicit release via `drmm_release_action()` and automatic execution on device teardown.
- Important symbols: `managed_test_priv`, `drm_action()` completion callback, `drm_test_managed_release_action()`, `drm_test_managed_run_action()`, `drm_managed_test_init()`.
- Dependencies: DRM managed actions (`drmm_add_action_or_reset`, `drmm_release_action`), DRM device registration, KUnit helpers for mock device/DRM device creation, wait queues/timeouts.
- Integration role: checks that drmm-managed cleanup hooks behave predictably around device register/unregister lifecycles, which matters for drivers relying on deferred teardown ordering.
- Risks: asynchronous verification uses a short `TEST_TIMEOUT_MS`; failures may indicate ordering/regression issues in managed cleanup rather than business logic bugs in the tests themselves.
- Study note: the init comment explains an important lifetime rule: the test-private struct must outlive both parent device and `drm_device` to observe post-release callback effects.
