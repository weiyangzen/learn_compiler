# Research: sources/bpf-next/drivers/gpu/drm/drm_atomic_uapi.c

Source group: `group-001626-c2b56f86c436`
Grouped report: `Docs/researches/groups/group-001626-c2b56f86c436_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_atomic_uapi.c`
- Purpose: atomic UAPI marshalling layer for property get/set and `DRM_IOCTL_MODE_ATOMIC`, translating userspace object/property blobs into staged `drm_atomic_state`.
- Important symbols: `drm_atomic_set_mode_for_crtc`, `drm_atomic_set_mode_prop_for_crtc`, `drm_atomic_set_crtc_for_plane`, `drm_atomic_set_fb_for_plane`, `drm_atomic_set_colorop_for_plane`, `drm_atomic_set_crtc_for_connector`, per-object property setters/getters, `drm_atomic_set_property`, `prepare_signaling`, `complete_signaling`, and `drm_mode_atomic_ioctl`.
- Property coverage: CRTC mode/active/VRR/LUT/CTM/background/out-fence/scaling/sharpness; plane FB/in-fence/CRTC/src-dst geometry/alpha/blend/rotation/zpos/colorspace pipeline/damage/scaling/hotspot; connector CRTC/TV/link/HDR/content protection/colorspace/writeback/max_bpc/privacy/broadcast RGB; colorop bypass/interpolation/data blobs. Blob replacement validates element sizes and updates refcounted state.
- Explicit sync and signaling: IN fences arrive via plane `IN_FENCE_FD`; OUT fences are staged through `out_fence_ptr` on CRTC/connectors and converted into sync files in `prepare_signaling`; page-flip events are also allocated there. `complete_signaling()` either installs FDs or unwinds events/fds and resets userspace pointers to `-1`.
- Integration role: this is the main userspace entrypoint feeding the helper core. It allocates `drm_atomic_state`, acquires modeset locks with backoff handling, parses object/property arrays, optionally marks async flip, then calls `drm_atomic_check_only`, `drm_atomic_commit`, or `drm_atomic_nonblocking_commit`.
- Risks/study notes: async flips are tightly restricted by `drm_atomic_check_prop_changes()` and plane helper `atomic_async_check`; connector DPMS is intentionally blocked in atomic property writes; writeback FB is one-shot; the ioctl retry path depends on `-EDEADLK` plus `drm_atomic_state_clear()`. Study this file alongside the commit helpers to understand where ref acquisition, validation, and event/fence ownership transition from UAPI staging to commit execution.
