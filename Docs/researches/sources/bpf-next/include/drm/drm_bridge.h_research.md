# Research: sources/bpf-next/include/drm/drm_bridge.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_bridge.h`
- Purpose: comprehensive DRM bridge framework API. It describes bridge callbacks, atomic/non-atomic sequencing, bridge chain traversal, bus-format negotiation, HDMI/DP audio/CEC/infoframe integration, and bridge object lifetime.
- Important symbols: `struct drm_bridge_funcs` is the key vtable, spanning attach/detach, legacy mode hooks, atomic hooks, state duplication/reset, output/input bus-format negotiation, mode validation/check, detect/get_modes/EDID/HPD, HDMI infoframe and audio ops, DP audio ops, CEC ops, and debugfs; `struct drm_bridge` embeds `drm_private_obj base`, bridge-chain links, refcount, ops bitmask, HDMI/audio metadata, HPD callback state, and `next_bridge`; chain helpers and scoped iteration macros manage traversal with references.
- Dependencies: includes `drm_atomic.h`, `drm_encoder.h`, `drm_mode_object.h`, `drm_modes.h`, plus Linux list/mutex/cleanup helpers. It depends heavily on connector, bridge-state, EDID, HDMI codec, I2C, OF, and panel types via forward declarations.
- Integration role: bridges model display pipeline elements between encoder and connector/panel. Atomic bridges participate as private atomic objects via the `drm_private_obj` base and `drm_bridge_state`, and bridge-chain helpers let the core validate and program entire downstream chains consistently.
- Risks: this API mixes deprecated legacy hooks with atomic replacements; drivers must not implement conflicting semantics. Many ops are conditionally mandatory based on flags (`DRM_BRIDGE_OP_*`) or use of atomic hooks. Refcount-safe chain traversal matters because bridges can hot-unplug and `next_bridge` is specifically protected against UAF. Bus-format negotiation has fallback paths (`MEDIA_BUS_FMT_FIXED`) that bridge drivers must handle.
- Study notes: this file is a major abstraction boundary. Pay attention to the rules around `mode_valid` vs `mode_fixup` vs `atomic_check`, and how `drm_bridge` inherits from `drm_private_obj` to participate in atomic state like any other private object.
