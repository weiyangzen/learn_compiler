## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a hardware register bitfield mask/shift header for AMD GC 11.5.0 shader/graphics-core blocks. It contains only preprocessor constants: each register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, intended for composing, extracting, or testing MMIO register values in AMDGPU driver code.

Important visible register groups include:

- `RMI_*`: RMI/UTCL1 controls, scoreboard status, xbar arbitration, clock control, spare bits, client-ID maps, fault/retry/PRT status, and redundancy controls.
- `GCR_PIO_*`: PIO control/data fields for GCR register access, including done/ready/tag bits.
- `UTCL1_*`: L1 translation cache bypass, forced invalidation, page-size fields, hash selection, access logging, and busy/XNACK status.
- `GCMC_VM_*` and `GCMC_SHARED_*`: VM aperture, framebuffer, DRAM, MMIO, virtualization reset/function-ID, cacheable/local system memory, and local framebuffer controls.
- `GCVM_L2_*`: VM L2 cache control, invalidation, fault handling, parity, identity aperture, throttling, cache dump, bank selection, and credit safety fields.
- `GC_ATC_L2_*`: ATC L2 translation/cache controls, cache data layout, status/parity info, clock gating, memory power, and SDP port clock-enable fields.
- `GCL2TLB_*` / `GCUTC_*`: L2 TLB status and GPUVA/VMID translation assist request/response encoding.
- `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`: repeated per-context VM enable, page-table depth/block size, retry behavior, and protection-fault interrupt/default controls.
- `GCVM_INVALIDATE_ENG*`: repeated invalidation engine semaphore, request, acknowledge, and address range fields for engines `0` through at least `17` in this chunk.

Dependencies are implicit: this header depends on C preprocessing and is normally consumed by AMDGPU register access helpers/macros elsewhere. The constants use `L`-suffixed 32-bit masks, so consuming code must apply appropriate casts when combining with wider register values.

Integration role: this file is an ABI-like hardware contract between driver code and GC 11.5.0 register layout. Other driver code can use these definitions to set individual fields without hardcoding numeric bit positions. The `addressBlock:` comments partition definitions by hardware decode block and are useful for locating the functional area of a register.

Risks and maintenance notes:

- The chunk begins mid-definition, so earlier context is unavailable; do not assume the first visible line is syntactically complete.
- Repeated blocks such as `GCVM_CONTEXTn_CNTL`, `GCVM_INVALIDATE_ENGn_REQ`, and `GCVM_INVALIDATE_ENGn_ACK` are highly mechanical. Copy/paste or generator errors would be hard to spot manually.
- Several masks span high bits, including `0x80000000L`; signedness-sensitive code should avoid treating these as signed longs.
- Reserved/spare fields are exposed as masks. Driver code should be cautious about writing them unless hardware documentation explicitly permits it.
- Fault-control fields such as `CRASH_ON_NO_RETRY_FAULT`, `CRASH_ON_RETRY_FAULT`, protection-fault enable bits, retry bits, and invalidation fields directly affect VM fault behavior and GPU stability.

Study notes: read this file as generated register metadata, not algorithmic code. The naming convention is the main structure: `REGISTER__FIELD__SHIFT` gives the low bit, while `REGISTER__FIELD_MASK` gives the occupied bit range. To set a field, callers typically mask/shift values into the register; to decode status, mask then shift down. The address-block comments provide the best conceptual map of the graphics VM, ATC/TLB, UTCL1, and RMI subsystems visible in this chunk.
