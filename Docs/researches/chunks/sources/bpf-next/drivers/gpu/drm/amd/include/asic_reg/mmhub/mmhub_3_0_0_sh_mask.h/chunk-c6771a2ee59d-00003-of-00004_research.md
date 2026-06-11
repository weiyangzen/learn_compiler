## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 3.0.0 register bitfield header. It defines `__SHIFT` and `_MASK` macros for MMHUB/MMVM/MMUTCL2/MMMC register fields, used by C driver code to compose, extract, and update memory-management hardware registers without hard-coded bit positions.

Important symbol groups visible here:

- `MMVM_L2_*`: L2 VM cache control/status/fault registers, including cache sizing, force-miss controls, parity status/control, clock gating, busy status, PTE cache dump controls, bank selection, and credit safety fields.
- `MMVM_L2_PROTECTION_FAULT_*`: fault control/status/address/default-address fields. These expose fault classification such as walker errors, permission faults, mapping errors, client ID, RW/atomic, VMID, VF/VFID, and PRT.
- `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`: repeated per-context VM control fields. Each context has enable, page-table depth/block size, retry behavior, and per-fault interrupt/default enable bits.
- `MMVM_CONTEXTS_DISABLE`: a 16-bit disable bitmap for contexts 0-15.
- `MMVM_INVALIDATE_ENG0..17_*`: repeated invalidation engine semaphore, request, acknowledge, and address-range fields. Requests include per-VMID invalidate bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection-fault-status clearing, logging, and 4K-only invalidation.
- `MMVM_CONTEXT0..15_PAGE_TABLE_*`: per-context page-table base/start/end address low/high fields. Base address fields shown are full 64-bit split into lo/hi 32, while start/end logical page-number high fields use 4 bits.
- `MMVM_L2_*PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`: shared and per-context fragment-size/bank-select fields for PF/VF PTE cache behavior.
- `MMMC_VM_L2_PERFCOUNTER*` and `MMUTCL2_PERFCOUNTER*`: performance counter configuration/result fields, including event select ranges, mode, enable, clear, triggers, saturation behavior, and counter lo/hi/compare-value fields.
- `MMMC_VM_FB_SIZE_OFFSET_VF0..15`: per-VF framebuffer size/offset packing, with low 16 bits for size and high 16 bits for offset.
- `MMMC_VM_*` shared PF fields: framebuffer offset, system aperture default address, steering, memory power light-sleep timing, cacheable/local sysmem/local FB address windows, aperture control, local FB lock, clock gating, busy control, and no-allocate policy.

Dependencies are purely preprocessor-level. This header does not include code, types, or functions in the visible chunk. It is intended to be consumed by AMDGPU register access helpers elsewhere, usually together with companion offset headers and macros that shift/mask values into MMIO register writes.

Integration role: this file is ABI/binary-tooling relevant because the numeric masks and shifts encode the hardware register layout. Any driver logic that programs MMHUB VM contexts, handles GPU page faults, invalidates TLB/PTE caches, controls SR-IOV PF/VF aperture mappings, or samples MMHUB performance counters depends on these constants matching the ASIC register spec.

Risks:

- The file is highly repetitive; copy/generation errors in one context, invalidation engine, or VF macro could silently program the wrong hardware bit.
- Many fields are split across lo/hi registers. Callers must preserve page-number/address unit assumptions and combine low/high fields correctly.
- Several masks cover multi-bit fields, not booleans, despite similar naming. Callers must shift values before masking or use established field helper macros.
- Fault-control bits can alter interrupt, retry, default-page, and crash behavior; incorrect composition may hide faults or make faults fatal.
- This chunk starts mid-definition and ends truncated at `#define MM`, so file-level guards, includes, license, and following macros are not visible here.

Study notes: treat this as generated register metadata, not hand-authored logic. The most important patterns are the repeated per-context VM controls, repeated invalidate-engine request/ack protocol, fault-status decoding fields, and PF/VF aperture fields. When tracing driver behavior, search for these macro names in MMHUB initialization, VM fault handling, TLB invalidation, SR-IOV setup, and performance counter code.
