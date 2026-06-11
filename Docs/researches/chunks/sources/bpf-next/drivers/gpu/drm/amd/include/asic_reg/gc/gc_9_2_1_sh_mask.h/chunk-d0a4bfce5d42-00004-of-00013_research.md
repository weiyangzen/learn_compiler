## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.2.1. It contains only preprocessor constants: `*_SHIFT` values and `*_MASK` values for programming or decoding GPU MMIO registers. The visible portion is focused on VM context control, VM invalidation engines, memory-controller VM aperture/location controls, and GCEA address/priority/decode controls.

Important symbol groups:

- `VM_CONTEXT14_CNTL`, `VM_CONTEXT15_CNTL`: per-VMID context enable, page table depth/block size, retry behavior, and protection fault interrupt/default enables for range, dummy page, PDE0, valid, read, write, and execute faults.
- `VM_CONTEXTS_DISABLE`: one disable bit per context `0..15`.
- `VM_INVALIDATE_ENG{0..17}_SEM`, `_REQ`, `_ACK`, `_ADDR_RANGE_LO32`, `_ADDR_RANGE_HI32`: fields for coordinating VM/TLB invalidation engines, including per-VMID request/ack masks, flush type, L1/L2 PTE/PDE invalidation bits, fault status clearing, semaphore state, and address range bounds.
- `VM_CONTEXT{0..15}_PAGE_TABLE_BASE_ADDR_*`, `_START_ADDR_*`, `_END_ADDR_*`: 32-bit low/high page directory and logical page number fields for VM page table configuration.
- `MC_VM_*`: memory-controller VM registers for MMIO base/limit, PCI MMIO enable, VGA hole, top-of-DRAM, framebuffer offset/location, system aperture defaults, steering, cacheable/local HBM ranges, XGMI LFB region sizing, and L1 TLB behavior.
- `GCEA_*`: graphics client/effective-address controls for DRAM and IO client-to-group mapping, group-to-VC mapping, lazy request accumulation, CAM depth/reorder limits, burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masks, address normalization, DRAM hole handling, bank/channel/rank/chip-select decode, hash controls, and per-address-decoder selectors.

Dependencies are implicit: this header is meant to be included by AMDGPU kernel driver code alongside corresponding register offset headers. The naming convention pairs each hardware register field with a shift and mask so call sites can compose register values with bit operations or local helper macros. There are no functions, types, includes, or runtime dependencies visible in this chunk.

Its integration role is ABI/binary-tooling relevant because these constants encode the hardware register layout. Driver code that writes MMIO registers depends on these masks matching the GC 9.2.1 hardware specification exactly. The repeated engine/context patterns also suggest code elsewhere may index registers by engine or VM context while using these field definitions for packing values.

Risks and maintenance notes:

- The file is likely machine-generated; manual edits are risky because a single incorrect bit mask or shift can silently corrupt GPU VM setup, invalidation, memory aperture routing, or DRAM address decoding.
- Many fields repeat across contexts, engines, DRAM/IO, read/write, and decoder instances. Copy/paste drift is easy to miss in review.
- Several masks use high bits such as `0x80000000L` and `0xC0000000L`; consumers should avoid signedness surprises when combining values.
- This chunk starts mid-definition and ends truncated at `GCEA_IO_WR_PRI_URGENCY_MASK__CID16_MASK__SHIFT`, so completeness cannot be assessed from this view alone.

Study notes: read this as a register schema, not executable logic. The most important pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; the former gives the bit offset, the latter gives the valid field bits. For VM behavior, focus on the `VM_CONTEXT*`, `VM_INVALIDATE_ENG*`, and page-table address groups. For memory topology and performance tuning, focus on `MC_VM_*` and `GCEA_*` decode/priority groups.
