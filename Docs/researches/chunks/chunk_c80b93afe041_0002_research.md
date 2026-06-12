# Chunk Research: chunk_c80b93afe041_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_sh_mask.h`  
Line range: 2538-3815

## Scope

This chunk is the tail of the VCN 2.0.0 shift/mask register-field header. It contains preprocessor constants only: no functions, structs, inline helpers, storage definitions, or executable control flow. The exported API is a large set of `#define` names that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for UVD/VCN hardware registers consumed by AMDGPU VCN driver code.

The chunk starts mid-register with the final `UVD_LMI_SWAP_CNTL` memory-controller swap masks, continues through multiple decode, VCPU, ring-buffer, semaphore, context, clock-gating, DMA, encode, scratch, and LMI/MMSCH register groups, and ends the header guard at line 3815.

## API Surface

The API pattern is consistent:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit offset for a hardware field.
- `REGISTER__FIELD_MASK` gives the field mask already positioned in the 32-bit register value.
- Register groups are introduced by comments such as `//UVD_VCPU_CNTL` or `//UVD_SUVD_CGC_STATUS`; the comments are not compiled but serve as generated grouping metadata.
- All masks in this chunk are 32-bit constants with an `L` suffix. Some fields cover full 32-bit payloads, for example data, CRC, scratch, BAR low/high halves, and generic command payload registers.

Major exported register families visible in this range:

- Memory swap/addressing and general decode: `UVD_LMI_SWAP_CNTL`, `UVD_UDEC_ADR`, `UVD_MP_SWAP_CNTL`, `UVD_GPCOM_SYS_CMD`, `UVD_GPCOM_SYS_DATA0/1`.
- MPC and cache/performance controls: `UVD_MPC_*`, `UVD_MPC_SET_*`, luma/chroma search/hit counters, pitch, mux, ALU, perf latency counters.
- VCPU memory windows and execution controls: `UVD_VCPU_CACHE_OFFSET0..8`, `UVD_VCPU_CACHE_SIZE0..8`, `UVD_VCPU_NONCACHE_OFFSET0/1`, `UVD_VCPU_NONCACHE_SIZE0/1`, `UVD_VCPU_CNTL`, `UVD_VCPU_PRID`, `UVD_VCPU_TRCE`, `UVD_VCPU_TRCE_RD`.
- Reset/status/job/ring-buffer controls: `UVD_SOFT_RESET`, `UVD_STATUS`, `UVD_JOB_START`, `UVD_JOB_DONE`, `UVD_RBC_*`, `UVD_RB_*`, and output/ring variants such as `UVD_RB_*2`, `UVD_RB_*4`, `UVD_OUT_RB_*`.
- Semaphore and context-save/restore control: `UVD_SEMA_*`, `UVD_CXW_*`, `UVD_STOP_CONTEXT`, `UVD_CONTEXT_ID`, `UVD_CONTEXT_ID2`, `UVD_CBUF_ID`.
- Clock gating and power/status controls for sub-UVD blocks: `UVD_ENGINE_CNTL`, `UVD_SUVD_CGC_GATE`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_CTRL`.
- Memory BAR and VMID controls: VCPU cache BAR low/high pairs, VCPU non-cache BAR low/high pairs, RBC IB/RB 64-bit BAR pairs, MMSCH non-cache BAR pairs `NC0..NC7`, `UVD_LMI_MMSCH_NC_VMID`, `UVD_LMI_MMSCH_CTRL`, and `UVD_LMI_ARB_CTRL2`.
- DMA/encode diagnostics and scratch registers: `MDM_DMA_*`, `MDM_ENC_PIPE_BUSY`, `MDM_WIG_PIPE_BUSY`, `UVD_ENC_PIPE_BUSY`, `UVD_ENC_REG_INDEX/DATA`, `UVD_VERSION`, `UVD_GP_SCRATCH8..23`, `UVD_SCRATCH_NP`, `UVD_NO_OP`.

## Control Flow

There is no runtime control flow in this chunk. Control flow exists in external AMDGPU/DRM code that includes this header and uses the constants to compose register writes or decode register reads.

The implied hardware operation flow represented by these fields is:

- Configure address translation, VMID, and LMI memory apertures through cache/non-cache offsets, BAR low/high halves, VMID selectors, swap fields, and memory coherency/VM flags.
- Start and monitor VCPU and UVD engine execution through `UVD_VCPU_CNTL`, `UVD_ENGINE_CNTL`, job start/done bits, and global status bits.
- Manage ring-buffer traffic through RBC/RB base, size, read pointer, write pointer, polling, and buffer status fields.
- Handle semaphores and context save/restore using `UVD_SEMA_*` timeout/control fields and `UVD_CXW_*` event, scan, shift, and save-area fields.
- Monitor or gate sub-blocks through reset, busy, and clock-gating status fields, including SUVD clock-gating gate/status/control registers and encode/MDM busy registers.

The file layout itself has generated ordering rather than branch structure. A visible address-block transition appears at line 3144 (`uvd0_uvdnpdec`), and another at line 3710 (`uvd0_uvdnp2dec`), indicating that subsequent register-field macros belong to different generated address blocks.

## State Model

All state described here is hardware MMIO register state; the header does not allocate or mutate software state.

Important state categories exposed by the macros:

- VCPU execution state: `UVD_VCPU_CNTL` includes error IRQ bits, soft reset controls, abort request, clock/trace enable, timeout disable, SUVD enable, PRB timeout value, and feature/offload bits.
- Reset state: `UVD_SOFT_RESET` exposes per-block reset request bits for RBC, LBSI, LMI, VCPU, UDEC, CSM, CXW, TAP, MPC, EFC, IH, MPRD, IDCT, LMI_UMC, SPH, MIF, LCM, SUVD plus reset-status bits for VCLK/DCLK domains.
- Ring-buffer state: `UVD_RBC_RB_CNTL`, `UVD_RBC_RB_RPTR`, `UVD_RBC_RB_WPTR`, `UVD_RBC_WPTR_STATUS`, `UVD_RBC_BUF_STATUS`, and `UVD_RBC_IB_SIZE_UPDATE` expose buffer sizing, fetch/update behavior, pointer positions, poll behavior, and valid/read/write address windows.
- Semaphore state: `UVD_SEMA_TIMEOUT_STATUS` has wait-incomplete, wait-fault, signal-incomplete, and clear bits; three timeout-control registers carry enable, count, and resend timer fields.
- Context state: `UVD_CXW_*` fields describe context-write enable, scan enable, start/finished indicators, save area address/size, interrupt enables, event occurrence bits, scan area offset, restore/save flags, and shift count.
- Clock-gating state: `UVD_SUVD_CGC_GATE` gates many codec sub-blocks and codec-specific variants; `UVD_SUVD_CGC_STATUS` reports clock status for matching VCLK/DCLK domains; `UVD_SUVD_CGC_CTRL` controls mode bits.
- Encode/DMA busy state: `MDM_DMA_STATUS`, `MDM_ENC_PIPE_BUSY`, `MDM_WIG_PIPE_BUSY`, and `UVD_ENC_PIPE_BUSY` expose busy flags for encode, entropy, motion/data-management, memory-interface, BSP/BSD, EFC, and WIG/LCM pipelines.
- Memory aperture state: BAR high/low and offset/size registers split 64-bit addresses and memory-window sizing across 32-bit fields. VMID fields are packed as 4-bit selectors.

## Dependencies

This header depends only on C preprocessor inclusion. Its semantic dependencies are external:

- Register address definitions are expected to live in the paired VCN 2.0.0 offset header, commonly named like `vcn_2_0_0_offset.h`; this chunk provides field shifts/masks but not register MMIO addresses.
- AMDGPU register access helpers outside this file are expected to use these constants with read/modify/write operations, field extractors, or direct register-value construction.
- The correctness of every constant depends on the generated ASIC register specification for VCN 2.0.0. There is no in-file validation tying masks to field widths beyond the naming convention.
- Address-block comments (`uvd0_uvdnpdec`, `uvd0_uvdnp2dec`) imply generated register-space segmentation that must line up with offset definitions in other chunks/files.

## Risks

- A wrong shift or mask silently corrupts hardware register programming. Because this file is compile-time data, such errors may only appear as firmware boot failures, hangs, reset failures, broken decode/encode, or power-management instability.
- Many controls are safety-sensitive for hardware sequencing: reset, clock gating, VCPU timeout, abort, ring fetch/update, semaphore timeout, and memory VMID/BAR fields can affect liveness and memory isolation.
- Multiple similarly named ring registers exist (`UVD_RB_*`, `UVD_RB_*2`, `UVD_RB_*4`, `UVD_OUT_RB_*`, `UVD_RBC_RB_*`). Consumers must use the variant matching the intended ring or engine path.
- Several full-width masks (`0xFFFFFFFFL`) expose raw data payloads. Callers need to ensure values have already been validated or aligned before writing to BAR, command, scratch, CRC, context, and no-op/data registers.
- BAR and base address low fields often start at bit 6 or bit 4, implying alignment requirements. Passing an unaligned address into code that simply masks/shifts may discard low bits.
- The chunk ends the header guard. If merged with adjacent chunks incorrectly, trailing definitions or the guard boundary could be lost or duplicated.

## Unresolved Cross-Chunk References

- Lines 2538-2539 are the end of `UVD_LMI_SWAP_CNTL`; the earlier fields for that register are in the previous chunk.
- Register address macros corresponding to these field masks are outside this chunk and likely outside this file in a paired offset header.
- Earlier VCN/UVD register groups and the opening include guard are in previous chunks; this chunk only shows the final `#endif`.
- Some field names require hardware context not present here, such as `CXW`, `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `MMSCH`, `WIG`, `BSP`, and `BSD`; their operational meaning must be reconciled with driver call sites or AMD register documentation.
- Address-block ordering before `uvd0_uvdnpdec` and after `uvd0_uvdnp2dec` should be checked during per-file merge to preserve the generated register-map boundaries across chunks.
