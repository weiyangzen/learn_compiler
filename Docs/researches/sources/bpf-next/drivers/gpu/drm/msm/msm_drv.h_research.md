# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_drv.h

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_drv.h`
- Purpose: central internal header for MSM DRM, collecting shared structs, helper macros, subsystem declarations, and inline locking/timing helpers.
- Important symbols: `struct msm_drm_private`, `struct msm_hrtimer_work`, `UERR`, `DBG`, `FIELD`, `timeout_to_jiffies()`, feature-conditional registration stubs, and many forward declarations for KMS/GPU/HDMI/DSI/DP/GEM subsystems.
- Dependencies: broad Linux/DRM internal headers, plus optional subsystem configs.
- Integration role: the contract surface between most files in this driver subtree.
- Risks: lock-order and resource-lifetime assumptions are encoded here indirectly through helpers and structure comments; misuse elsewhere can be subtle. `struct msm_drm_private` mixes GPU, KMS, memory accounting, debugfs, and stall-on-fault state, so it is the key shared state object.
- Study notes: read the comments on LRUs, fault-stall fields, and helper macros; they explain the driver’s intended invariants better than many call sites do.
