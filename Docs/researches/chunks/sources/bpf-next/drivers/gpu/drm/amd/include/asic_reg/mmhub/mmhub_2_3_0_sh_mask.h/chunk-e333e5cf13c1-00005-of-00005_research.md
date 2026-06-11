## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB register field header. It defines bit shifts and masks for MMHUB 2.3.0 virtual-memory invalidation engines and MML2 TLB status/performance-counter registers. The file is consumed as C preprocessor constants by low-level AMDGPU register programming code.

Important symbols visible here:

- `MMVM_INVALIDATE_ENG6_*` through `MMVM_INVALIDATE_ENG17_*`: repeated register field definitions for invalidation engines.
- Per engine register groups:
  - `*_SEM`: semaphore bit at shift `0x0`, mask `0x00000001L`.
  - `*_REQ`: invalidation request fields, including `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L2 PTE/PDE invalidation bits, L1 PTE invalidation, fault-address clear, logging, and 4K-only invalidation.
  - `*_ACK`: per-VMID acknowledgment bits and semaphore acknowledgment.
  - `*_ADDR_RANGE_LO32` / `*_ADDR_RANGE_HI32`: logical page address range encoding.
  - `*_RESERVE0/1/2`: full-width dummy masks.
- `MML2TLB_TLB0_STATUS_*`: status bits for TLB busy state and parity-error detection.
- `MML2TLB_PERFCOUNTER0_CFG` through `MML2TLB_PERFCOUNTER3_CFG`: performance counter selection, mode, enable, and clear fields.
- `MML2TLB_PERFCOUNTER_RSLT_CNTL_*`: shared result/control selector and trigger fields.
- `MML2TLB_PERFCOUNTER_LO/HI_*`: low/high counter result fields, with high word also carrying `COMPARE_VALUE`.

Dependencies are implicit: this header provides constants only and depends on C preprocessor inclusion by AMDGPU driver code. The visible chunk has no functions, structs, includes, or runtime logic. It ends with `#endif`, so the include guard or conditional wrapper is above the chunk and not visible.

Integration role: these macros are ABI/hardware-interface relevant. Driver code can compose register values using `*_SHIFT` and `*_MASK` rather than hard-coded bit numbers. The repeated invalidation-engine layout suggests software can address multiple hardware invalidation engines with identical field semantics, but engine register addresses are likely defined elsewhere.

Risks and gotchas:

- The first visible token is truncated: `LIDATE_ENG6_REQ__INVALIDATE_L2_PDE1_MASK`, so this chunk starts mid-definition/context.
- Because these are hardware register masks, incorrect edits can cause GPU VM invalidation, TLB flush, fault handling, or performance-counter programming bugs.
- The `L` suffix means these constants have type `long`; call sites should still be careful about 32-bit register writes and signedness.
- Large repeated macro blocks are prone to copy/paste drift. In the visible range, ENG7-ENG17 appear structurally consistent.
- Reserved/dummy masks are full-width, but visible code does not explain whether software should write them, preserve them, or ignore them.

Study notes: read this file alongside the corresponding register-offset header for `mmhub_2_3_0` and the AMDGPU MMHUB/GMC code that issues VM invalidation requests. The key pattern is request/ack/semaphore coordination per invalidation engine, plus optional address-range restriction through low/high logical page address fields.
