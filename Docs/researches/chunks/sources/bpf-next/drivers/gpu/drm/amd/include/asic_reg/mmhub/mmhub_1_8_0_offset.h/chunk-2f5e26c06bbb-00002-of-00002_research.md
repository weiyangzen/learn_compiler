## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`

This chunk is a generated-style AMDGPU MMHUB 1.8.0 register offset header. It defines symbolic MMIO register offsets and matching `_BASE_IDX` constants for MMHUB address blocks, mainly VM/TLB/cache/performance-counter control surfaces. All visible `_BASE_IDX` values are `0`.

Important register groups visible here include:

- `PCTL0_*`: slice and UTCL2 misc/deep-sleep/busy configuration near the start of the chunk.
- `MC_VM_MX_L1_*`: L1 TLB status and L1 performance counter configuration/result registers.
- `ATC_L2_*`: ATC L2 control, cache data, status, clock-gating, memory power, DSM index/control, and performance counter registers.
- `VM_L2_*` / `VML2_*` / `UTCL2_*`: VM L2 control/status, dummy/protection fault reporting, identity aperture configuration, ECC/EDC controls, clock-gating, and cache parity registers.
- `VM_CONTEXT[0-15]_*`: per-VM-context control plus page table base/start/end address low/high register pairs.
- `VM_INVALIDATE_ENG[0-17]_*`: invalidate semaphore, request, acknowledgement, and address-range low/high registers for 18 invalidate engines.
- `MC_VM_*`: framebuffer, AGP, system aperture, MMIO, DRAM/cacheable range, HBM/local memory, XGMI, host mapping, and shared virtualization registers.
- `*_VF[0-15]`: virtualization/SR-IOV-oriented framebuffer size/offset and PCIe ATS control registers.
- `MM_CANE_*`: CANE clock/error status registers, including correctable and uncorrectable error status low/high pairs.

Dependencies are purely preprocessor-level: consumers include this header to use named register constants instead of raw offsets. The header itself has no functions, types, includes, or runtime logic in this chunk. It relies on surrounding include guards, visible only at the closing `#endif`; the opening guard is outside the provided chunk.

Integration role: these constants are ABI/hardware-interface relevant. AMDGPU MMHUB code can pass these offsets to register read/write helpers, table initializers, debug paths, VM setup, TLB invalidation, ECC handling, performance counter configuration, and virtualization setup. The symbolic naming preserves register intent while keeping driver code tied to ASIC-specific offset maps.

Risks and maintenance notes:

- This is offset data, so a single wrong value can cause reads/writes to hit the wrong hardware register.
- Many register families are regular sequences, but not all ranges are contiguous; code must not assume arithmetic layout unless validated against this header.
- Low/high address pairs are common and must be programmed consistently.
- Invalidate engines span `0-17`, while VM contexts and VF controls span `0-15`; mixing those bounds would be an easy off-by-range bug.
- The chunk starts mid-file with a truncated-looking first symbol (`4_CFG_DAGB_BUSY`), so analysis of the complete preceding macro name and guard context is unavailable from this prompt.
