# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_plane.h

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_plane.h`
- Purpose: internal state carrier for Armada planes and access macros for precomputed geometry/address fields.
- Important symbols: `struct armada_plane_state` with `src_hw`, `dst_yx`, `dst_hw`, `addrs[2][3]`, `pitches[3]`, `interlace`; convenience macros like `armada_addr(state,f,p)`.
- Dependencies/integration: shared by primary and overlay plane code; wraps DRM’s `struct drm_plane_state`.
- Risks/study notes: declarations include `armada_drm_plane_cleanup_fb()` and `armada_plane_destroy_state()` but those definitions are not visible here, so ownership/lifetime details are split elsewhere. The macros assume `state` is an Armada plane state, so misuse on a foreign plane state would be unsafe.
