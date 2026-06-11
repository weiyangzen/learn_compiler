# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_drv.h

Source group: `group-001826-ab0c511ee667`
Grouped report: `Docs/researches/groups/group-001826-ab0c511ee667_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_drv.h`
- Purpose: primary internal vmwgfx umbrella header defining driver-wide constants, core structs, inline hardware helpers, and cross-module function declarations.
- Important symbols/configuration:
  - Driver identity/version constants, PCI IDs, memory placement constants (`VMW_PL_GMR`, `VMW_PL_MOB`, `VMW_PL_SYSTEM`), resource namespace enums, and display-unit/shader-model enums.
  - Core data structures:
    - `struct vmw_resource`: base resource object with guest-memory, dirty-tracking, pinning, and lifecycle hooks.
    - `struct vmw_surface_metadata` and `struct vmw_surface`: surface description plus legacy cursor snooper storage.
    - `struct vmw_sw_context`: execbuf validation/relocation/context state.
    - `struct vmw_private`: the master driver object aggregating DRM, TTM, caps, memory limits, managers, locks, PM state, and cached devcaps.
    - `struct vmw_user_object`: abstraction over either surface or BO handles.
  - Inline helpers:
    - device extraction helpers `vmw_priv()`, `vmw_priv_from_ttm()`, `vmw_fpriv()`.
    - register/FIFO accessors `vmw_write()`, `vmw_read()`, `vmw_fifo_mem_read()/write()`, `vmw_fence_read()/write()`, `vmw_irq_status_read()/write()`.
    - capability predicates `has_sm4_context()`, `has_sm4_1_context()`, `has_sm5_context()`, `has_gl43_context()`, `vmw_is_cursor_bypass3_enabled()`, `vmw_has_fences()`.
    - command reservation macros `VMW_CMD_RESERVE` / `VMW_CMD_CTX_RESERVE`.
- Dependencies:
  - Pulls in broad Linux, DRM, TTM, and vmwgfx-specific headers; this is the internal nexus tying most modules together.
- Integration role:
  - Establishes the ABI between vmwgfx translation units: every major subsystem function prototype is declared here, and many inline helpers encode the SVGA2/SVGA3 hardware split.
- Risks:
  - Header is large and highly coupled; small changes to core structs like `vmw_private` or `vmw_resource` can ripple across the whole driver.
  - `vmw_write()/vmw_read()` use per-access locking for SVGA2 port IO but not for SVGA3 MMIO, so callers must still reason about higher-level register sequencing.
  - `struct vmw_private` mixes multiple lock domains and lifetime domains; misuse can easily create ordering bugs.
- Study notes:
  - Treat this file as the map of the driver architecture: `vmw_private` shows subsystem ownership, and the prototype blocks indicate how functionality is partitioned across source files.
  - The cursor snooper plumbing is visible here via `struct vmw_cursor_snooper` embedded in `struct vmw_surface`, which explains why legacy cursor updates can be derived from surface DMA traffic.
