## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`

Partial C header defining AMD GC 11.5.0 register offsets for the DRM AMDGPU stack. The visible chunk is pure preprocessor data: a copyright/license block, header guard `_gc_11_5_0_OFFSET_HEADER`, and many `#define` constants mapping symbolic register names to numeric offsets plus paired `*_BASE_IDX` values.

Purpose: provide ABI/hardware-facing register address metadata for graphics/compute blocks. Consumers can refer to stable symbolic names such as `regSDMA0_CNTL`, `regGRBM_STATUS`, `regCP_STAT`, `regSQ_CONFIG`, `regGCVM_L2_CNTL`, etc., instead of hard-coded offsets.

Important visible organization:
- `addressBlock` comments group registers by hardware block and give a base address, but the base addresses are comments only in this chunk.
- `gc_sdma0_sdma0dec` is the largest visible block, covering SDMA0 control/status, microcode, queue ring buffers, doorbells, preemption, mid-command save data, and queues 0 through 7.
- SDMA hypervisor/perf/power blocks use `*_BASE_IDX 1`, e.g. `regSDMA0_UCODE_ADDR`, `regSDMA0_PERFCNT_*`, `regGFX_ICG_SDMA0_CTRL`.
- Core graphics blocks include GRBM (`regGRBM_*`), CP command processor (`regCP_*`), primitive/geometry frontend (`regVGT_*`, `regWD_*`, `regGE_*`, `regPA_*`), shader/SQ/SPI/SX blocks, texture blocks (`regTD_*`, `regTA_*`), GDS, render backend/color/depth (`regDB_*`, `regCB_*`, `regGB_*`), GCEA arbitration, RMI, UTCL1, GCMC/GCVM virtual memory, ATC L2, and L2 TLB registers.
- VM-related ranges are highly regular: contexts 0-15, invalidation engines 0-17, page table base/start/end address register pairs, and low/high 32-bit address pairs.

Dependencies are minimal in the visible text: no includes, typedefs, structs, or functions. The file depends only on C preprocessor inclusion and on downstream code knowing how to combine register offsets with `*_BASE_IDX` and the AMD register access helpers.

Integration role: this is a generated-style hardware map header. It is likely included by AMDGPU GC 11.5.0 implementation code and paired with separate mask/shift headers for bit fields. The symbols are compile-time constants used in MMIO/register programming, diagnostics, reset paths, queue setup, VM invalidation, perf counters, and clock/power controls.

Risks and gotchas:
- Numeric offset collisions are visible across blocks, especially when `BASE_IDX` differs; consumers must preserve the paired base index.
- `regCP_RB0_RPTR` and `regCP_RB_RPTR` intentionally share offset `0x0f60`, so name aliases may exist.
- `regSDMA0_GPU_IOV_VIOLATION_LOG_BASE_IDX` appears without a visible matching offset macro in this chunk.
- The chunk ends mid-definition at `regGCUTCL2_PERFCOUNTER3_CFG_BASE_IDX`, so do not treat the visible text as a complete compilable header.
- Because these are hardware register constants, small value/name edits can cause severe device bring-up, reset, VM, or queue-management failures.

Study notes: read this as a register dictionary, not executable logic. Track patterns by block prefix first, then by repeated low/high, context-indexed, queue-indexed, and perf-counter-indexed families. For compiler or binary-tooling study, this file is useful as an example of large generated C header data that expands the preprocessor symbol space but contributes no runtime control flow by itself.
