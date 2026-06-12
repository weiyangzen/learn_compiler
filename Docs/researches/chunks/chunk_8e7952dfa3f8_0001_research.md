# Chunk Research: chunk_8e7952dfa3f8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`  
Line range: 1-2574

## Scope

This chunk is the opening slice of a generated AMD GPU register bitfield-mask header for GC 11.0.0. It contains the copyright/license block, include guard `_gc_11_0_0_SH_MASK_HEADER`, the complete `gc_sdma0_sdma0dec` address block, and the first few definitions of the following `gc_sdma0_sdma1dec` block. The source file is 41,664 lines, so this chunk is only the start of the header.

The exported API is entirely preprocessor macros. Each visible register field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`, a numeric bit offset.
- `<REGISTER>__<FIELD>_MASK`, a bit mask, commonly with an `L` suffix.

There are no C functions, types, variables, or runtime initialization in this chunk.

## API Surface

The chunk starts with `SDMA0_*` masks for the SDMA0 decoder:

- Top-level SDMA0 control and identity registers: `SDMA0_DEC_START`, `SDMA0_F32_MISC_CNTL`, global timestamp low/high, `SDMA0_POWER_CNTL`, `SDMA0_CNTL`, `SDMA0_ID`, and `SDMA0_VERSION`.
- SDMA0 command/control tuning registers: `SDMA0_CHICKEN_BITS`, `SDMA0_CHICKEN_BITS_2`, `SDMA0_CNTL1`, `SDMA0_HBM_PAGE_CONFIG`, `SDMA0_BA_THRESHOLD`, `SDMA0_ATOMIC_CNTL`, `SDMA0_RELAX_ORDERING_LUT`, `SDMA0_GLOBAL_QUANTUM`, `SDMA0_CRD_CNTL`, `SDMA0_RLC_CGCG_CTRL`, `SDMA0_AQL_STATUS`, `SDMA0_TLBI_GCR_CNTL`, and `SDMA0_TILING_CONFIG`.
- Addressing and fetch state: `SDMA0_GB_ADDR_CONFIG`, `SDMA0_GB_ADDR_CONFIG_READ`, ring/IB fetch offsets, physical address low/high, hole address low/high, scratch RAM data/address, timestamp capture, and microcode checksums.
- Status and diagnostics: `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`, `SDMA0_STATUS4_REG`, `SDMA0_STATUS5_REG`, `SDMA0_STATUS6_REG`, `SDMA0_INT_STATUS`, `SDMA0_ERROR_LOG`, `SDMA0_CLOCK_GATING_STATUS`, `SDMA0_FED_STATUS`, EDC configuration/counter/clear registers, and dummy/public debug registers.
- UTCL1/MMU-related fields: `SDMA0_UTCL1_CNTL`, watermarks, timeout, page attributes, read/write status, invalidation controls, read/write XNACK address/status pairs, and DBIT address/index helpers.
- Queue control blocks for SDMA0 queues 0 through 7. Each queue repeats a mostly identical macro family for ring-buffer control, base addresses, read/write pointers, writeback/poll addresses, IB control and base/size fields, skip count, context status, doorbell status/log/offset, CSA address, schedule control, preemption controls, AQL controls, minor pointer update, mid-command data slots 0-10, and mid-command control.

At the end of the chunk, line 2556 starts the `gc_sdma0_sdma1dec` address block. Lines 2557-2574 include complete `SDMA1_DEC_START`, `SDMA1_F32_MISC_CNTL`, timestamp, and power-control macros, plus only the first two `SDMA1_CNTL` shift definitions. The `SDMA1_CNTL` masks and remaining SDMA1 registers continue after this chunk.

## Control Flow

There is no executable control flow. The only compile-time flow is the include guard:

- `#ifndef _gc_11_0_0_SH_MASK_HEADER`
- `#define _gc_11_0_0_SH_MASK_HEADER`

The closing `#endif` is outside this chunk. Consumers include this header to compile symbolic bit operations against memory-mapped GPU registers. Typical use is to combine a base register address from the companion offset header with these masks/shifts for read-modify-write, polling, and field extraction.

The logical hardware-control flow implied by the macros is:

1. Configure global SDMA0 behavior with `SDMA0_CNTL`, power, clock-gating, chicken/tuning, address-config, and UTCL1/MMU fields.
2. Configure queue-local ring buffers and IB state through per-queue `SDMA0_QUEUE<n>_*` registers.
3. Enable/disable or poll queue state using `RB_ENABLE`, `CONTEXT_STATUS`, doorbell, preempt, and status bits.
4. Inspect fault, ECC/EDC, XNACK, timeout, and status registers for diagnostics and recovery.

## State Model

The state represented by this chunk is hardware register state, not software-owned storage.

- Most fields describe persistent hardware configuration bits until changed by driver register writes.
- `*_STATUS*`, `*_ERROR_LOG`, `*_FED_STATUS`, EDC, and XNACK fields expose latched or live hardware state for polling and diagnostics.
- Queue registers model eight independent SDMA0 queue contexts. The repeated queue families suggest consumers can either use queue-specific macro names or derive queue register addresses elsewhere while reusing bit layouts.
- Ring-buffer and indirect-buffer fields expose address alignment constraints through nonzero shifts and low-bit-cleared masks, for example pointer/address fields with shifts of `0x2` or `0x5`.
- Several fields are explicitly reserved. Consumers must avoid treating reserved fields as stable driver API unless another hardware document or generated header revision confirms their semantics.

## Dependencies and Consumers

This chunk depends only on the C preprocessor; it does not include other headers in the visible range. Its definitions must be consistent with companion GC 11.0.0 register offset headers, especially the matching `gc_11_0_0_offset.h`/address-definition files used by AMDGPU code.

Repository consumers visible from include search include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c`
- display and SOC integration files that include the same generated header.

One direct use visible in `amdgpu_amdkfd_gfx_v11.c` manipulates `SDMA0_QUEUE0_RB_CNTL__RB_ENABLE_MASK` in SDMA queue enable/disable paths. That makes queue-control mask correctness operationally important for KFD/AMDGPU SDMA scheduling.

## Risks

- This is generated hardware-interface data. Any incorrect shift or mask can cause writes to the wrong hardware bits, leading to queue hangs, bad address programming, interrupt issues, or GPU faults.
- The chunk boundary splits `SDMA1_CNTL`: line 2574 contains only `SDMA1_CNTL__SEM_WAIT_INT_ENABLE__SHIFT`. The corresponding remaining shifts and masks are outside this chunk, so this report cannot validate SDMA1 control completeness.
- The header contains repeated queue macro families. Mechanical copy or generation errors can be subtle because queue 0-7 layouts are highly similar but must remain aligned with the underlying register map.
- Many masks use 32-bit values with an `L` suffix, including high-bit masks such as `0x80000000L`. Consumers should use unsigned-width-safe operations where compiler integer width/sign rules might matter.
- Reserved fields are exposed as macros. Driver code writing whole registers must preserve reserved bits unless hardware documentation says otherwise.
- Address/pointer masks encode alignment. Consumers that shift or mask in the wrong order can silently truncate GPU addresses, especially for ring-buffer pointer writeback, IB base, CSA address, and poll address fields.

## Unresolved Cross-Chunk References

- The include guard close and all later address blocks are outside this chunk.
- `SDMA1_CNTL` starts at the chunk end and continues after line 2574, so SDMA1 interrupt/preempt/fault-control masks cannot be summarized completely here.
- The rest of the `gc_sdma0_sdma1dec` block, and any subsequent GC, CP, GDS, shader, or graphics-register blocks in the same file, are outside this range.
- Companion offset/register-address definitions are required to understand where these bitfields are applied in MMIO space.
- Consumer code determines register sequencing, locking, reset order, and read-modify-write policy; this chunk only provides symbolic bit positions.
