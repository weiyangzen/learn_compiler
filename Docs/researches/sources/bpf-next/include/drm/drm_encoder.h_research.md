# Research: sources/bpf-next/include/drm/drm_encoder.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_encoder.h`
Defines the encoder object model: `drm_encoder_funcs`, `drm_encoder`, managed alloc/init helpers, ID lookup, mask/index helpers, and iteration macros. Important fields are `encoder_type`, `possible_crtcs`, `possible_clones`, current `crtc`, bridge chain, and optional debugfs hooks. It depends on `drm_crtc.h`, mode object/types, and utility headers, and integrates as the middle stage between CRTC timing generation and connector/bridge output. Main risks are the stable-index bitmask invariants and the distinction between legacy `encoder->crtc` state and atomic routing via connector state.
