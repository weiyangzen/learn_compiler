# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_hvs.c

Source group: `group-001820-2809dd4a72dd`
Grouped report: `Docs/researches/groups/group-001820-2809dd4a72dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_hvs.c`
- Purpose: manages the HVS (Hardware Video Scaler) shared compositing engine: register/debugfs exposure, display list memory, LUT/filter resources, channel startup/shutdown, underrun handling, COB/LBM/UPM setup, and HVS hardware init across VC4/VC5/VC6.
- Important symbols/configuration:
  - Debugfs support includes register dumps, display-list dumps, underrun counter, and VC6 UPM allocation state.
  - Display-list/filter helpers: `vc4_hvs_upload_linear_kernel()`, `mitchell_netravali_1_3_1_3_kernel`.
  - Channel control is generation-specific: `vc4_hvs_init_channel()` / `vc6_hvs_init_channel()`, `vc4_hvs_stop_channel()`, `vc4_hvs_atomic_enable/disable/flush`.
  - Resource managers are created in `__vc4_hvs_alloc()` for DLIST, LBM, and on VC6 also UPM.
  - Hardware init splits into `vc4_hvs_hw_init()` and `vc6_hvs_hw_init()`, then `vc4_hvs_cob_init()` partitions the composite output buffer.
- Dependencies:
  - DRM atomic/KMS core, `vc4_crtc` / `vc4_plane` state helpers, `drm_mm`, platform/clock/firmware APIs.
  - `vc4_kms.c` consumes HVS global state and clock/load calculations; HDMI code consults `hvs` capability flags for HDMI 2.0 support.
- Integration role:
  - This file is the shared compositor backend for all display outputs. CRTC code builds per-plane display list fragments; HVS code allocates memory, writes final display lists, programs channel state, and reports underruns.
  - BCM2711/BCM2712 probing also determines max core clock via firmware and publishes `vc5_hdmi_enable_hdmi_20` / `vc5_hdmi_enable_4096by2160`, which directly influence HDMI mode validity.
- Risks:
  - Channel/display-list state spans hardware, per-CRTC state, and global allocators; ordering bugs can manifest as underruns or stale display lists.
  - Generation branching is pervasive and semantic, not cosmetic; VC4/5 and VC6 use materially different register models.
  - `vc4_hvs_hw_init()` contains duplicated “Set AXI panic mode” logic, suggesting historical churn and a place to read carefully before refactoring.
- Study notes:
  - For modeset flow, follow `vc4_hvs_atomic_check()` -> `vc4_hvs_atomic_enable()` -> `vc4_hvs_atomic_flush()`.
  - For platform bring-up, follow `vc4_hvs_bind()` -> `__vc4_hvs_alloc()` -> generation-specific HW init -> filter upload -> COB init.
