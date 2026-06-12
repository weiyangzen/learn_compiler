# Chunk Research: chunk_be835e4749dc_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`
Line range: 4839-7300

## Scope

This chunk is a generated-style slice of the AMD MMHUB 2.0.0 shift/mask header. It contains preprocessor constants for hardware register bitfields, not executable driver logic. The exported API is a set of `#define` macros ending in `__SHIFT` or `_MASK`, grouped by register-name comments and address-block comments.

The range contains 2,124 `#define` lines: 1,060 shift macros and 1,064 mask macros across 324 visible register names. It starts in the tail of the `MM_ATC_L2_CNTL2` bitfield definitions and ends at `MMVM_PCIE_ATS_CNTL_VF_1`, before the remaining VF ATS control registers.

## APIs And Data Defined

The visible interface is the macro naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these macros with matching MMHUB register offsets and AMDGPU register read/write helpers to pack, update, or extract individual fields.

Major register families in this chunk:

- Tail of `mmhub_mmutcl2_mmatcl2dec`: ATC L2 cache data, status, parity/error status, clock/power controls, and SDP port clock-enable fields.
- `mmhub_mmutcl2_mmvml2pfdec`: MMVM L2 cache controls, invalidation policy, status, dummy page fault address/control, protection fault control/status/address/default-address fields, context1 identity aperture/physical offset fields, L2 cache partitioning, real-time class grouping, reserved-client bank selection, cache parity controls, IH logging, clock gating, GCR, and walker throttle registers.
- `mmhub_mmutcl2_mmvml2vcdec`: 16 VM context control registers, a context-disable bitmap, invalidation engine semaphore/request/ack registers for engines 0-17, invalidation address ranges, and page table base/start/end registers for contexts 0-15.
- `mmhub_mmutcl2_mmvml2pldec` and `mmhub_mmutcl2_mmvml2prdec`: eight L2 performance counter configuration registers, result control, and counter low/high result fields.
- `mmhub_mmutcl2_mmvmsharedhvdec`: VF framebuffer size/offset windows for VFs 0-31, MARC enable/base/relocation/length fields for four windows, IOMMU enable/performance bits, and the start of PCIe ATS control fields for PF and VFs.

## Control Flow

There is no runtime control flow in this range. There are no functions, branches, loops, conditionals, structs, enums, or storage definitions. The ordering is the generated register-map order:

1. Complete the ATC L2 cache/status/power/SDP bitfield block that began before this chunk.
2. Define L2 VM cache, fault, identity aperture, logging, parity, clock, and walker-throttle fields.
3. Define per-context translation controls, invalidation engines, invalidation address ranges, and page-table address fields.
4. Define L2 performance counter programming and result fields.
5. Define shared hypervisor-facing VF aperture, MARC remap, IOMMU, and ATS fields, ending mid-ATS VF sequence.

Hardware sequencing such as enabling contexts, invalidating TLBs, polling acknowledgements, clearing fault status, or reading performance counters is supplied by driver code outside this header.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate kernel objects, or take locks.

The constants indirectly describe mutable MMHUB hardware state. When used by register access code, these fields control or observe:

- ATC L2 cache entries, cached virtual/physical page data, parity/error reporting, clock gating, memory light sleep, and SDP port handshakes.
- MMVM L2 cache enablement, queue sizing, PDE/PTE cache modes, cache invalidation, forced cache misses, bank selection, fragment sizes, parity injection/checking, and busy/error status.
- Fault handling policy for range, PDE, translation, NACK, dummy-page, valid/read/write/execute faults, retry/no-retry interrupts, crash-on-fault behavior, fault status decoding, and captured fault addresses.
- Context-level VM translation setup: enable bits, page-table depth/block size, retry behavior, per-fault interrupt/default handling, context disable bits, page table base, and logical start/end apertures.
- Invalidation engines: ownership semaphore bits, per-VMID invalidation request masks, flush type, L2 PTE/PDE and L1 PTE invalidation selectors, protection-fault status clearing, logging requests, 4K-only invalidation, acknowledgement masks, and logical address ranges.
- Performance counter selection, range/end selection, mode, enable/clear, result select, start/stop triggers, stop-on-saturate, and low/high counter result state.
- SR-IOV and hypervisor-visible memory translation state, including per-VF framebuffer size/offset, MARC base/relocation/length/read-only/enable controls, global IOMMU enable, performance optimization, PCIe ATS STU, and ATC enable bits.

## Dependencies

Visible and inferred dependencies:

- The companion offset header for MMHUB 2.0.0 is expected to define matching register address macros for these register names, most likely under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/`.
- AMDGPU MMHUB/GMC/VM code includes this generated header and uses these `__SHIFT` and `_MASK` macros with register access helpers for bit packing and read-modify-write operations.
- The full file's include guard, license, and earlier address-block context are outside this chunk.
- The authoritative source for the bit positions is AMD's generated register database or hardware specification; this chunk alone cannot prove masks match silicon behavior.
- The macros live in the C preprocessor global namespace after inclusion, so consumers must include the MMHUB 2.0.0 header that matches the target ASIC generation.

## Risks And Invariants

- Boundary risk: line 4839 starts after the `MM_ATC_L2_CNTL2` register comment and after several shift fields for that register; only the final `L2_CACHE_VMID_MODE` and `L2_CACHE_UPDATE_WILDCARD_REFERENCE_VALUE` shifts plus masks are visible in this chunk.
- Boundary risk: line 7300 ends at `MMVM_PCIE_ATS_CNTL_VF_1`; the VF ATS sequence continues after this chunk, so VFs 2 and later are unresolved here.
- For every complete field, the mask must match the shift and field width. Mismatches silently corrupt register packing/extraction.
- Many fields are control bits with hardware side effects: invalidation request bits, fault-status clear bits, parity force bits, cache force-miss bits, counter clear bits, and crash-on-fault bits are not ordinary passive state.
- Per-engine invalidation macros are highly repetitive for engines 0-17. Copy/paste or generation errors are hard to spot because the field layout is intentionally identical across engines.
- Context control macros are repeated for contexts 0-15; using a macro from the wrong context can program the wrong VMID/context aperture while appearing type-correct to the preprocessor.
- Fault control fields distinguish retry, no-retry, default-page, interrupt, status-clear, and crash behavior. Consumers must preserve unrelated bits and follow hardware sequencing when clearing or allowing fault-address updates.
- Page table base fields are full 64-bit values split into LO32/HI32 registers, while context start/end and some fault/default/MARC fields expose only high 4 or high 20 bits in the high register. Consumers must use the matching address width and alignment rules.
- VF framebuffer and MARC registers affect SR-IOV or hypervisor-visible address translation. Incorrect masks could map a VF to the wrong framebuffer aperture or relocation window.
- The generated header does not encode access type, write-one-to-clear semantics, reset values, ordering requirements, or required polling delays.

## Unresolved Cross-Chunk References

- The beginning of the file, include guard, license, earlier address blocks, and most of the `mmhub_mmutcl2_mmatcl2dec` ATC L2 block precede line 4839.
- The `MM_ATC_L2_CNTL2` register comment and its first four shift fields are immediately before this chunk.
- The rest of the PCIe ATS VF register sequence, starting with `MMVM_PCIE_ATS_CNTL_VF_2`, continues after line 7300.
- Matching offset macros, register base indices, and access helpers are outside this shift/mask chunk.
- Driver code that sequences MMHUB initialization, VM context setup, TLB invalidation, fault handling, SR-IOV aperture programming, MARC setup, and performance counter reads is outside this header and must be consulted to determine runtime behavior.
