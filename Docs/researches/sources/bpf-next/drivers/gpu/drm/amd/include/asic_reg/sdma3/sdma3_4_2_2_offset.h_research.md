# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_offset.h

Source group: `group-001535-05d6ed4d572e`
Grouped report: `Docs/researches/groups/group-001535-05d6ed4d572e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_offset.h`

Purpose: register-offset definition header for AMD `sdma3` hardware block version `4_2_2`. It exposes preprocessor constants for MMIO register offsets and paired `BASE_IDX` selectors under the `sdma3_sdma3dec` address block, with a documented base address of `0x79000`.

Important symbols/configuration:
- Header guard: `_sdma3_4_2_2_OFFSET_HEADER`.
- Global/control register offsets near the block base:
  - microcode/programming: `mmSDMA3_UCODE_ADDR`, `mmSDMA3_UCODE_DATA`, `mmSDMA3_PROGRAM`, `mmSDMA3_UCODE_CHECKSUM`
  - VM/addressing/control: `mmSDMA3_VM_CNTL`, `mmSDMA3_VM_CTX_LO/HI`, `mmSDMA3_VM_CTX_CNTL`, `mmSDMA3_MMHUB_CNTL`, `mmSDMA3_GB_ADDR_CONFIG`
  - status/error/power: `mmSDMA3_STATUS_REG`, `mmSDMA3_STATUS1_REG`, `mmSDMA3_STATUS2_REG`, `mmSDMA3_STATUS3_REG`, `mmSDMA3_ERROR_LOG`, `mmSDMA3_POWER_CNTL`, `mmSDMA3_CLK_CTRL`
  - UTCL1/IOMMU-facing controls: `mmSDMA3_UTCL1_*`, `mmSDMA3_GPU_IOV_VIOLATION_LOG*`
- Per-engine/per-queue register families repeat in structured ranges:
  - `GFX_*`
  - `PAGE_*`
  - `RLC0_*` through `RLC7_*`
- Each register macro has a companion `*_BASE_IDX` macro, consistently set to `1` in this file.

Dependencies:
- Pure macro header; no includes and no types/functions.
- Intended to be consumed by AMDGPU/DRM driver code that combines these offsets with the block base and matching bitfield/mask headers to perform register reads/writes.

Integration role:
- Acts as ABI-like hardware metadata between driver source and SDMA3.4.2.2 silicon.
- The repeated queue families suggest integration with command submission, ring-buffer management, indirect buffers, doorbells, context save area addresses, preemption, and status polling for multiple SDMA execution contexts.

Risks:
- This file is mechanically dense; wrong offset usage would silently target the wrong hardware register.
- The macros encode offsets, not full addresses; callers must correctly add the block base and use the right access path.
- Similar names across `GFX`, `PAGE`, and `RLCn` banks make copy/paste mistakes likely.
- Version coupling is strict: using this header with a different SDMA IP revision would be hazardous.

Study notes:
- Treat it as a register map, not logic.
- Learn the layout by families: global block controls first, then queue-specific banks.
- For driver behavior, pair this file with the corresponding bitfield header and the SDMA engine implementation that programs `RB_*`, `IB_*`, `DOORBELL*`, `CSA_ADDR_*`, and `PREEMPT` registers.
