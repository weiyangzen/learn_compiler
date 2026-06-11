# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite_uapi.c

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite_uapi.c`
- Purpose: implements the userspace-facing colorkey ioctl path for sprite planes.
- Important symbols: `intel_sprite_set_colorkey_ioctl()`, `intel_plane_set_ckey()`, and `has_dst_key_in_primary_plane()`.
- Behavior: validates `drm_intel_sprite_colorkey.flags`, rejects simultaneous source+destination keying, forbids destination keying on VLV/CHV, looks up the overlay plane by `plane_id`, and commits the change through an internal atomic state.
- Platform-specific policy: source keying is cleared if applied to the primary plane; on display version 9+ destination keying is effectively configured on the primary plane, so sprite-plane requests may be redirected or suppressed.
- Dependencies: DRM atomic state allocation/lookup/commit, modeset acquire context/backoff for `-EDEADLK`, plane lookup via `drm_plane_find()`, and i915 plane/crtc wrappers.
- Integration role: bridges legacy i915 colorkey userspace API onto modern atomic plane state.
- Risks: behavior depends heavily on plane type and display generation; destination-key rules on SKL+ are easy to misunderstand; plane lookup explicitly requires `DRM_PLANE_TYPE_OVERLAY`, so the ioctl will not operate on arbitrary planes even if ids are valid.
- Study notes: the key design point is that this is not direct register programming; it mutates plane state and lets normal atomic commit machinery apply the change.
