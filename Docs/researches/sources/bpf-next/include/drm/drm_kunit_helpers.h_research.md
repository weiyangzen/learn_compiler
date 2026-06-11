# Research: sources/bpf-next/include/drm/drm_kunit_helpers.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_kunit_helpers.h`
- Purpose: KUnit-only helper API for constructing mock DRM devices and common KMS objects in tests.
- Important symbols: allocation helpers for `struct device` and `struct drm_device`, atomic state creation, primary plane/CRTC creation, connector enablement, and display-mode utilities (`drm_kunit_display_mode_from_cea_vic`).
- Dependencies/configuration: depends on `kunit/test.h`, `drm_drv.h`, and device-managed allocation. The inline `__drm_kunit_helper_alloc_drm_device()` allocates a temporary `drm_driver`, sets `driver_features`, and passes it to the more general constructor.
- Integration role: provides test scaffolding without forcing each DRM unit test to open-code fake device/driver creation.
- Risks/study notes: these helpers encode assumptions about devm lifetime and test-managed cleanup. For research, pay attention to the “embedded `drm_device` inside outer type” pattern used by the macros; tests rely on correct `size` and `offsetof()`.
