# Research: sources/bpf-next/include/drm/drm_audio_component.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_audio_component.h`
- Purpose: defines the component-style handshake between DRM display drivers and HDA/audio drivers for HDMI/DP audio control.
- Important symbols: `drm_audio_component_ops` exposes DRM-side services (`get_power`, `put_power`, `codec_wake_override`, `get_cdclk_freq`, `sync_audio_rate`, `get_eld`); `drm_audio_component_audio_ops` exposes HDA-side callbacks (`pin_eld_notify`, `pin2port`, optional `master_bind`/`master_unbind`); `drm_audio_component` stores both vtables and a `master_bind_complete` completion.
- Dependencies: `linux/completion.h`, `linux/types.h`, plus `struct device`/module ownership.
- Integration role: serves as a direct cross-subsystem ABI inside the kernel so audio drivers can query display pipeline power/state and DRM can notify ELD/pin changes without routing through userspace.
- Risks: function-pointer contracts are strict and timing-sensitive. Power-well cookies from `get_power` must round-trip back to `put_power`. Port/pipe numbering must match between subsystems. Partial ELD copies are explicitly allowed, so callers must handle truncation.
- Study notes: this is a bidirectional interface, not just a callback table. The naming split (`ops` vs `audio_ops`) is important when tracing which side owns which behavior.
