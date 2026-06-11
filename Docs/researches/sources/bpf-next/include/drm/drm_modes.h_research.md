# Research: sources/bpf-next/include/drm/drm_modes.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_modes.h`
- Purpose: kernel-internal display-mode representation and related mode construction, conversion, validation, sorting, and parsing utilities.
- Important symbols: `enum drm_mode_status`, `struct drm_display_mode`, initializer macros (`DRM_MODE`, `DRM_MODE_INIT`, `DRM_SIMPLE_MODE`), equality/match helpers, timing conversion helpers, CVT/GTF generators, OF parsing helpers, and command-line mode parsing.
- Dependencies/integration: depends on HDMI aspect-ratio enums, `drm_mode_object.h`, and connector definitions. `struct drm_display_mode` is the common currency between connectors, CRTCs, helpers, and userspace mode IOCTL translation.
- Integration role: this is the canonical timing model for KMS. It keeps both logical timings and hardware-adjusted CRTC timings in one object, with helper APIs to derive and compare them.
- Risks/study notes: the dual-timing model (`clock` vs `crtc_clock`, logical vs adjusted timings) is easy to misuse. Comments also stress that userspace can request custom modes outside probed lists, so validation must not rely solely on exposed connector modes.
