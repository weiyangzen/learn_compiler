# Chunk Research: chunk_1d5c3402b5ab_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 7173-9637

## Scope Summary

This chunk is part of a generated AMD GC 9.2.1 register shift/mask header. It contains C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for packed hardware register fields. There are no functions, structs, enums, variables, branches, loops, or executable statements.

The requested range starts inside the tail of `VM_CONTEXT13_CNTL`, where only the later protection-fault mask definitions are visible. It then covers complete definitions for `VM_CONTEXT14_CNTL`, `VM_CONTEXT15_CNTL`, VM context-disable bits, VM invalidate engine fields, page-table base/start/end address fields for contexts 0-15, shared VM/aperture registers, and a large GCEA memory-controller/effective-address section. The range ends mid-register in `GCEA_IO_WR_PRI_URGENCY_MASK`; only `CID0_MASK` through `CID18_MASK` shift definitions are visible, with the remaining fields and all matching masks in the next chunk.

Address-block boundaries visible in this chunk:

- Continuation of a VM context/invalidation block from an earlier chunk.
- `gc_utcl2_vmsharedpfdec`, beginning at `MC_VM_NB_MMIOBASE`.
- `gc_utcl2_vmsharedvcdec`, beginning at `MC_VM_FB_LOCATION_BASE`.
- `gc_ea_gceadec`, beginning at `GCEA_DRAM_RD_CLI2GRP_MAP0`.

## APIs And Data Surface

The public API surface is macro-based. Consumers include this header and use names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` when packing, unpacking, or read-modify-writing GC 9.2.1 registers. The matching register offsets live in companion `*_offset.h` headers; this file only describes field locations within each register value.

Major macro families in this chunk:

- VM context fault control fields for contexts 13-15. `VM_CONTEXT14_CNTL` and `VM_CONTEXT15_CNTL` expose context enable, page-table depth/block size, retry controls, and interrupt/default enables for range, dummy page, PDE0, valid, read, write, and execute protection faults. The chunk begins with only the tail masks for the same field pattern on `VM_CONTEXT13_CNTL`.
- `VM_CONTEXTS_DISABLE`, a one-bit-per-context disable map for contexts 0-15.
- `VM_INVALIDATE_ENG0_SEM` through `VM_INVALIDATE_ENG17_SEM`, each exposing a single semaphore bit.
- `VM_INVALIDATE_ENG0_REQ` through `VM_INVALIDATE_ENG17_REQ`, each exposing a 16-bit per-VMID invalidate request field plus flush/invalidate control bits for L2 PTEs, L2 PDE0/PDE1/PDE2, L1 PTEs, and protection-fault status address clearing.
- `VM_INVALIDATE_ENG0_ACK` through `VM_INVALIDATE_ENG17_ACK`, each exposing a 16-bit per-VMID acknowledge field and semaphore acknowledge bit.
- `VM_INVALIDATE_ENG0_ADDR_RANGE_*` through `VM_INVALIDATE_ENG17_ADDR_RANGE_*`, splitting logical page address ranges into low `S_BIT`/`LOGI_PAGE_ADDR_RANGE_LO31` fields and high `LOGI_PAGE_ADDR_RANGE_HI5` fields.
- `VM_CONTEXT0_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, and `END_ADDR_*` through context 15, exposing low 32-bit and high 28-bit address fields for page-table bases and aperture ranges.
- Shared VM memory-controller and aperture registers: northbridge MMIO base/limit, PCI control/arbitration, top-of-DRAM and framebuffer offset/location, default system aperture address, steering, shared virtual reset, memory power light sleep, cacheable DRAM start/end, APT control, local HBM ranges/lock, XGMI local frame-buffer control/size, AGP top/bottom/base, system aperture low/high, and MX L1 TLB controls.
- GCEA DRAM client-to-group and group-to-VC maps for read/write paths. These map client IDs `CID0`-`CID31` into two-bit groups and group IDs into virtual-channel fields.
- GCEA DRAM scheduling controls: lazy request accumulation, CAM depth/reorder limits, page burst limits, priority age, queuing, fixed, urgency, and quantum threshold registers for read/write paths.
- GCEA address normalization and address decode controls: normalized base/limit windows, offsets, DRAM hole/trichannel settings, bank and miscellaneous decode configuration, DRAM address hash controls, harvest enable, per-decoder base addresses for chip-select and secondary chip-select groups, masks, address configuration, bank/row/column/rank-multiplier selectors, and row-bit inversion controls.
- GCEA I/O client-to-group maps and scheduling controls: read/write client maps, combine flush timers, group burst limits, priority age/queuing/fixed/urgency registers, and read urgency masks. The write urgency-mask register begins but is incomplete in this line range.

## Control Flow And Programming Model

There is no direct software control flow in this header. The implied usage flow is:

1. ASIC-specific AMDGPU code selects a GC 9.2.1 register offset from a companion offset header.
2. The caller uses these shift and mask macros to pack a desired field value or extract a field from a register read.
3. The caller performs the required MMIO, indirect register, or firmware-mediated access through driver helpers outside this file.
4. Hardware applies the field semantics; any ordering, polling, locking, or reset sequencing is encoded in the consuming driver code, not here.

Several hardware workflows are implied by naming. VM-management paths configure page-table depths and apertures, enable or disable contexts, issue TLB/cache invalidation requests per VMID, poll acknowledge bits, and program invalidation address ranges. Memory-aperture setup paths program system, framebuffer, AGP, HBM, XGMI, and cacheable DRAM windows. GCEA memory scheduling and address-decode paths configure request grouping, virtual-channel mapping, priority/urgency policies, address hashing, channel/bank/rank/column selection, and chip-select ranges.

The macro order follows generated register order, not a safe programming sequence. Repeated engine/context/register families are mechanically laid out so table-driven code can use the same field pattern across instances, but this header does not define loops or instance counts as C constructs.

## State Represented

The macros describe hardware register state, not software-owned state.

Visible VM state includes context enable/disable status, page-table geometry, fault retry behavior, fault interrupt/default handling, per-VMID invalidate request/acknowledge bitmaps, invalidation semaphores, invalidation logical address ranges, and context page-table base/start/end addresses.

Visible shared-memory/aperture state includes MMIO windows, PCI and arbitration bits, top-of-memory boundaries, framebuffer location and offset, default system aperture address, cacheable DRAM windowing, local HBM aperture windows and locking, XGMI local frame-buffer routing/size, AGP aperture boundaries, and MX L1 TLB configuration.

Visible GCEA DRAM and I/O scheduling state includes client classification into four groups, group-to-VC routing, lazy accumulation thresholds/timeouts, CAM depth and reorder limits, read/write burst limits, priority aging rates and coefficients, queueing/fixed/urgency coefficients, urgency modes, priority quantum thresholds, combine-flush timers, and per-CID urgency mask bits.

Visible GCEA address-decode state includes address normalization validity, legacy MMIO hole handling, interleave channel/address selection, destination fabric/socket/die interleave fields, base/limit/offset ranges, DRAM hole/trichannel controls, bank/decode miscellaneous fields, address hash masks for banks/page channels/chip selects, harvest enable bits, decoder 0 and decoder 1 chip-select base/mask/configuration fields, column selectors, bank selectors, row selectors, rank-multiplier selectors, channel-bit selectors, and row-MSB inversion controls.

## Dependencies

Direct dependencies are limited to the C preprocessor and the surrounding include guard from the full header. This chunk adds no include directives and relies on no local types or helper functions.

The field macros depend on external register-offset definitions for the same GC 9.2.1 ASIC family. Consumers need those offsets to identify which hardware register to access, and they need these shift/mask macros to manipulate fields within the register value.

The macros also depend on AMDGPU register-access infrastructure outside this file for address-space selection, read/write mechanics, synchronization, indirect indexing, and read-modify-write handling. Hardware documentation or generated metadata outside this chunk is needed to know reset values, legal field values, access permissions, write-one-clear behavior, latch behavior, and required sequencing.

The generated naming contract is itself a dependency. Source files may reference exact macro names such as `VM_INVALIDATE_ENG0_REQ__PER_VMID_INVALIDATE_REQ_MASK` or `GCEA_ADDRDEC1_COL_SEL_HI_CS23__COL15_MASK`; changing names, suffixes, or numeric values would break compile-time users or silently misprogram hardware.

## Risks And Invariants

Key risks:

- Bit position or mask errors in VM context, invalidation, and page-table fields can cause incorrect page-table setup, missed TLB invalidations, stale translations, or mishandled protection faults.
- The invalidate-engine families are highly repetitive. Mechanical edits can easily shift one engine out of pattern, mix request and acknowledge fields, or assign a mask to the wrong engine number.
- Address fields are split across low/high registers and often reserve low bits. Treating the visible masks as plain 64-bit address masks without the corresponding hardware address granularity can produce off-by-alignment programming.
- GCEA address-decode fields control memory routing, interleave, hashing, chip-select, channel, row, column, bank, and rank selection. Wrong field constants can corrupt memory-address mapping or route traffic to the wrong fabric/channel.
- Scheduling/priority fields for DRAM and I/O paths affect arbitration behavior. Incorrect masks can produce starvation, performance loss, or unexpected urgency behavior.
- The chunk starts and ends mid-register family. A consumer treating this report as complete would miss earlier `VM_CONTEXT13_CNTL` shifts/masks and the rest of `GCEA_IO_WR_PRI_URGENCY_MASK`.
- The `*_MASK` suffix is sometimes part of both the register name and the generated field suffix, producing identifiers such as `GCEA_IO_RD_PRI_URGENCY_MASK__CID0_MASK_MASK`. Renaming these for aesthetics would break generated-driver compatibility.

Useful invariants visible here:

- Complete register fields generally appear as paired `__SHIFT` and `_MASK` definitions.
- `VM_CONTEXT14_CNTL` and `VM_CONTEXT15_CNTL` repeat the same field layout as the visible tail of `VM_CONTEXT13_CNTL` and likely earlier VM context control registers.
- VM invalidate engines 0-17 share identical field layouts for semaphore, request, acknowledge, and address-range registers.
- VM page-table base/start/end address registers for contexts 0-15 share identical low/high field layouts.
- GCEA read/write DRAM and I/O scheduling registers are organized in mirrored read/write pairs with repeated four-group fields.
- Client-to-group map registers use two bits per client ID, packed as `CID0`-`CID15` in map0 and `CID16`-`CID31` in map1.

## Unresolved Cross-Chunk References

- Lines before 7173 contain the start of `VM_CONTEXT13_CNTL`, including its field shifts and earlier masks. This chunk only sees masks from `VALID_PROTECTION_FAULT_ENABLE_INTERRUPT_MASK` onward.
- Earlier chunks likely define `VM_CONTEXT0_CNTL` through `VM_CONTEXT12_CNTL` and other VM control/register families needed to compare all context layouts.
- The address block containing VM context and invalidate registers begins before this range; its comment and any block-level context are not visible here.
- Line 9637 ends inside `GCEA_IO_WR_PRI_URGENCY_MASK`. The remaining write urgency-mask shifts and all corresponding masks are in the following chunk.
- Runtime users are outside this header. This chunk identifies the available field macros but does not show which AMDGPU code paths program VM invalidation, memory apertures, or GCEA address decode on GC 9.2.1.
- Legal enumerated values for fields such as page-table depth, flush type, interleave count, urgency mode, priority coefficients, and address-decode selectors are not defined in this slice.
