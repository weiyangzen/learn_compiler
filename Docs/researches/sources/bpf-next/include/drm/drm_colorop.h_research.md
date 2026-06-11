# Research: sources/bpf-next/include/drm/drm_colorop.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_colorop.h`
- Purpose: defines the newer DRM “colorop” object model for per-plane color pipelines, including object/state types, property schema, initialization helpers, and stringification.
- Important symbols: `DRM_COLOROP_FLAG_ALLOW_BYPASS`; `enum drm_colorop_curve_1d_type` enumerating common transfer functions; `struct drm_colorop_state` with `bypass`, `curve_1d_type`, `multiplier`, blob `data`, and atomic-state backpointer; `struct drm_colorop` with mode object base, plane ownership, current state, standard property pointers, pipeline `next`, LUT interpolation metadata, and init helpers for 1D curve, 1D LUT, CTM, multiplier, and 3D LUT objects.
- Dependencies: includes `drm_mode_object.h`, `drm_mode.h`, `drm_property.h`; relies on atomic state, planes, property blobs, and enums like `drm_colorop_type` / interpolation types defined elsewhere.
- Integration role: extends DRM KMS with explicitly modeled, chainable color-processing stages attached to planes. `drm_atomic_state` in `drm_atomic.h` already contains a `colorops` array, so colorops participate directly in transactions.
- Risks: properties are type-dependent, so drivers/userspace must not assume every field is meaningful for every colorop. Current state is protected by a mutex in comments, but nonblocking commits may access it locklessly through atomic ordering, matching the general atomic-state hazards. The `next` pointer builds a pipeline graph; incorrect setup can misrepresent hardware topology.
- Study notes: this is a newer abstraction than classic CRTC color management. Compare it against `drm_color_mgmt.h`: that file focuses on CRTC/connector color properties, while this one models programmable per-plane stages as first-class KMS objects.
