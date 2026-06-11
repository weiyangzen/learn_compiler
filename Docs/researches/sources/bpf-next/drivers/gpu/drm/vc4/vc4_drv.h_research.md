# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_drv.h

Source group: `group-001819-f5ae85451402`
Grouped report: `Docs/researches/groups/group-001819-f5ae85451402_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_drv.h`
- **Purpose:** Central internal header defining VC4 core data structures, generation enum, BO/job/plane/CRTC state, register access macros, helper macros, and cross-file function prototypes.
- **Important symbols/config:** `struct vc4_dev` is the master device state for HVS, V3D, BO cache, purgeable pool, job queues, underrun/load tracking, and private atomic objects. `struct vc4_bo`, `struct vc4_exec_info`, `struct vc4_plane_state`, `struct vc4_crtc_state`, and `struct vc4_encoder` carry most runtime state. `wait_for()` and `__wait_for()` are widely used polling helpers.
- **Dependencies:** DRM atomic/GEM/DMA/MM/debugfs infrastructure, KUnit test-bug hooks in MMIO macros, and UAPI structs from `uapi/drm/vc4_drm.h`.
- **Integration role:** This file is the contract between the VC4 compilation units. It also codifies hardware topology abstractions: HVS channels, encoder types, PV/TXP data, and gen-specific register access via `HVS_READ6`.
- **Risks:** Very high coupling: changes here ripple across nearly all VC4 files. Several fields have delicate ownership/lifetime rules (`usecnt`, `madv`, `bin_bo_used`, `active_perfmon`, `current_dlist/current_hvs_channel` under `irq_lock`).
- **Study notes:** Build a mental map from `vc4_dev` outward. The most useful structs for later reading are `vc4_exec_info` for GPU submission and `vc4_crtc`/`vc4_crtc_state` for display commits.
