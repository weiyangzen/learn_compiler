# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_crtc.c

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_crtc.c`
- Purpose: DRM CRTC implementation for VKMS, including vblank-driven composer scheduling and atomic state management.
- Important symbols: `vkms_crtc_handle_vblank_timeout()` queues `composer_work` and tracks frame ranges for CRC catch-up; `vkms_atomic_crtc_duplicate_state()`/`destroy_state()`/`reset()` manage `vkms_crtc_state`; `vkms_crtc_atomic_check()` builds the `active_planes` z-ordered list; `vkms_crtc_init()` wires helpers, gamma size, color management, background color property, and ordered workqueue.
- Dependencies: DRM atomic/vblank helpers, DMA-fence signalling helpers, and composer entry points from `vkms_composer.c`.
- Integration role: this file feeds compositor inputs. It snapshots visible planes into driver state during atomic check and hands the current state to the worker during flush/vblank.
- Risks: `vkms_atomic_crtc_reset()` calls `__drm_atomic_helper_crtc_reset()` before checking allocation success; `active_planes` allocation is one-shot per state and depends on affected-plane enumeration being correct.
- Study notes: CRC generation is decoupled from vblank timing by workqueue execution, with `frame_start`/`frame_end` used to backfill missed frames when composition lags.
