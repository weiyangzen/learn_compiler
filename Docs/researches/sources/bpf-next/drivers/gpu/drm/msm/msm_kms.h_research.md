# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_kms.h

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_kms.h`
- Purpose: KMS interface header defining backend hooks, per-CRTC timer/thread helpers, and common `msm_kms` state.
- Key abstraction: `struct msm_kms_funcs` is the display-backend vtable for HW init, IRQ control, vblank control, atomic commit phases, pixel clock rounding, snapshot capture, destroy, and optional debugfs.
- State layout: `struct msm_kms` stores the backend, display sub-block handles (`hdmi`, `dsi`, `dp`), IRQ state, scanout VM, snapshot worker state, async-commit pending timers, ordered workqueue, and per-CRTC event threads.
- Inline helpers: `msm_kms_init()` allocates the ordered workqueue and initializes pending timers; `msm_kms_destroy()` tears timers/workqueue down. Macros help iterate only selected CRTCs by bitmask.
- Build/config role: wrapped in `#ifdef CONFIG_DRM_MSM_KMS`; when disabled, public init/uninit helpers become no-ops or `-ENODEV`.
- Study notes: comments around async commit semantics are important; cleanup state must tolerate multiple prepares before a flush/complete.
