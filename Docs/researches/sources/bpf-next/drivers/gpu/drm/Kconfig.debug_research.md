# Research: sources/bpf-next/drivers/gpu/drm/Kconfig.debug

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/Kconfig.debug`
DRM-specific debug and test knobs: dynamic-debug-based `drm.debug`, subsystem-local `-Werror`, header self-tests, allocator debug tracking, and multiple KUnit bundles (`DRM_KUNIT_TEST`, `DRM_TTM_KUNIT_TEST`, `DRM_SCHED_KUNIT_TEST`). Dependencies are intentionally strict (`BROKEN`, `EXPERT`, `STACKTRACE_SUPPORT`, `MMU`, `COMPILE_TEST`, `KUNIT`) and several tests auto-select helpers like `DRM_BUDDY` and `DRM_KMS_HELPER`. Integration role is developer/CI hardening rather than runtime functionality; risks are increased memory/build friction and the possibility of test-only configs pulling in large dependency sets. Study note: if investigating allocator behavior, `DRM_DEBUG_MM` and the KUnit entries are the visible hooks.
