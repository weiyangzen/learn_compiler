# Research: sources/bpf-next/drivers/gpu/drm/i915/display/skl_watermark.h

Source group: `group-001670-2bac7a729310`
Grouped report: `Docs/researches/groups/group-001670-2bac7a729310_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_watermark.h`

Purpose: interface for watermark, DBUF, DDB, SAGV, and related helper operations.

Important symbols/configuration:
- SAGV/public WM APIs: `intel_sagv_pre_plane_update()`, `intel_sagv_post_plane_update()`, `intel_crtc_can_enable_sagv()`, `intel_has_sagv()`.
- DDB/DBUF helpers: `skl_ddb_dbuf_slice_mask()`, `skl_ddb_allocation_overlaps()`, `intel_atomic_get_dbuf_state()`, `intel_dbuf_*`.
- WM lifecycle: `skl_wm_init()`, `intel_wm_state_verify()`, `skl_wm_crtc_disable_noatomic()`, `skl_wm_plane_disable_noatomic()`.
- IPC/debug: `skl_watermark_ipc_init()`, `skl_watermark_ipc_update()`, `skl_watermark_debugfs_register()`.
- Plane-side consumers: `skl_plane_wm_level()`, `skl_plane_trans_wm()`, `skl_plane_relative_data_rate()`, `skl_wm0_prefill_lines*()`.

Dependencies:
- Forward declarations for atomic/crtc/plane/display state types.

Integration role:
- Connects watermark computation code to plane programming, CDCLK/PM demand management, debugfs, and atomic global state management.

Risks:
- API surface spans both policy and hardware-state helpers; misuse could couple unrelated subsystems too tightly.

Study notes:
- This header is the best summary of what other display files are expected to call into `skl_watermark.c`.
