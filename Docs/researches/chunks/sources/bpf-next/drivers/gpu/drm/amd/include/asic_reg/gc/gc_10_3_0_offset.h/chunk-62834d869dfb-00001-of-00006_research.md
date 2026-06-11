## Partial File: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`

**Purpose**  
Register-offset definition header for AMD GPU GC 10.3.0 hardware blocks. It exposes `#define` macros mapping symbolic register names to MMIO offsets plus companion `*_BASE_IDX` values, so low-level DRM/AMDGPU code can address hardware registers without hardcoding literals.

**Important symbols / configuration**  
Visible content is entirely macro data, organized by hardware address block comments:
- Global SQ debug registers: `mmSQ_DEBUG_STS_GLOBAL`, `mmSQ_DEBUG_STS_GLOBAL2`, `mmSQ_DEBUG`.
- `gc_sdma0_sdma0dec` and `gc_sdma1_sdma1dec`: very large register maps for SDMA engines 0 and 1.
  - Common control/status: `*_CNTL`, `*_STATUS_REG`, `*_POWER_CNTL`, `*_CLK_CTRL`, `*_CHICKEN_BITS`, `*_VERSION`, `*_ID`.
  - Queue/ring management families:
    - `GFX_*` ring/IB/doorbell registers.
    - `PAGE_*` ring/IB/doorbell registers.
    - `RLC0_*` through `RLC7_*` ring/IB/doorbell registers.
  - VM/TLB/cache-related knobs: `*_UTCL1_*`, `*_TLBI_GCR_CNTL`, `*_TILING_CONFIG`, `*_GB_ADDR_CONFIG`.
  - Debug/error/maintenance: `*_ERROR_LOG`, `*_EDC_*`, `*_QUEUE_RESET_REQ`, `*_SCRATCH_RAM_*`, `*_MIDCMD_*`.
- `gc_grbmdec`: GRBM/global graphics control and status, including `mmGRBM_STATUS*`, `mmGRBM_SOFT_RESET`, `mmGRBM_PWR_CNTL*`, scratch regs, read/write error regs.
- `gc_cpdec`: command processor status/debug space, including `mmCP_*` busy/stalled status, instruction pointers, scratch/index/data regs, queue thresholds, ROQ/STQ/MEQ counters.
- `gc_padec`: primitive assembly / geometry front-end related offsets such as `mmVGT_*`, `mmPA_*`, `mmWD_*`, `mmGE_*`, shader-array config, DMA primitive control.

The naming pattern is consistent:
- `mm<REGNAME>`: offset constant.
- `mm<REGNAME>_BASE_IDX`: index selector, `0` in all visible entries here.
- Address block comments provide grouping and nominal base address metadata, but the actual macros hold per-block offsets.

**Dependencies**  
- This header depends on consumers that know how to combine these offsets with the proper MMIO base/window for GC 10.3.0 hardware.
- It pairs naturally with companion headers defining bitfields/masks for the same registers; this file alone provides offsets only.
- Kernel driver code likely includes this file in ASIC-version-specific register access paths, but no direct include/use sites are visible in the chunk.

**Integration role**  
This is ABI-adjacent hardware-description data for the driver. It forms part of the contract between AMDGPU code and the underlying GPU IP blocks:
- SDMA programming and queue management.
- GRBM status/reset/power management.
- CP scheduling/debug/status access.
- Front-end geometry/primitive assembly configuration.

Because these are symbolic offsets, any runtime code that writes or reads registers for GC 10.3.0 likely routes through this header, either directly or via generated access tables/macros.

**Risks**  
- High blast radius from wrong constants: a single bad offset can make register accesses hit unrelated hardware state.
- Duplication-heavy structure: `SDMA0`/`SDMA1` and `RLC0..7` families are mechanically repetitive, so copy/paste or generation errors are hard to spot by eye.
- The `*_BASE_IDX` values are uniformly `0` in the visible chunk; if other ASIC generations vary, portability bugs can arise when code assumes that invariant globally.
- This chunk ends mid-block (`mmPA_SC_BINNER_EVENT_CNTL_3`), so any study or verification based only on this excerpt is incomplete.

**Study notes**  
- Read this as a hardware map, not logic. The meaningful structure is in naming and block layout.
- For understanding SDMA, track the repeated ring pattern: `RB_CNTL`, `RB_BASE`, `RPTR/WPTR`, `IB_*`, `DOORBELL`, `CSA_ADDR`, `PREEMPT`, `MIDCMD_*`.
- GRBM and CP sections are useful anchor points for debugging hangs and busy/stall conditions because they expose status/error/instruction-pointer registers.
- To reason about actual register programming semantics, this file must be paired with field-definition headers and call sites that perform the reads/writes.
