# Chunk Research: chunk_c34d57ce82f8_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`  
Line range: 12438-14887

## Scope

This chunk is a generated-style AMD GC 10.1.0 register shift/mask header segment. It contains only C preprocessor constants for bit positions and masks; it defines no functions, structs, enums, storage, includes, or executable logic.

The range starts inside `GCVM_CONTEXT2_CNTL`, continues through GCVM context control and invalidation registers, crosses two GCMC shared VM address blocks, then covers a large part of the GCEA DRAM/address decode block. It ends inside `GCEA_ADDRDEC1_ADDR_CFG_CS01`.

Major visible areas:

- Tail of `GCVM_CONTEXT2_CNTL` plus complete `GCVM_CONTEXT3_CNTL` through `GCVM_CONTEXT15_CNTL`.
- `GCVM_CONTEXTS_DISABLE`, which has one disable bit per context 0-15.
- `GCVM_INVALIDATE_ENG0` through `GCVM_INVALIDATE_ENG17` semaphore, request, acknowledge, and address range fields.
- `GCVM_CONTEXT0` through `GCVM_CONTEXT15` page table base, start, and end address low/high fields.
- `gc_gcvmsharedpfdec` and `gc_gcvmsharedvcdec` GCMC VM/aperture controls for MMIO, PCI, DRAM top, framebuffer, AGP, system aperture, reset, HBM address windows, and L1 TLB behavior.
- `gc_gceadec` GCEA controls for client-to-group and group-to-VC maps, request lazy/queue/CAM/priority tuning, address normalization, address hashing, harvested address windows, and channel-select address decode registers.

## APIs And Macro Surface

The public API is macro-only. Each visible register field follows the generated convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these constants with matching GC 10.1.0 register-offset headers and AMDGPU register helpers or generic bitfield operations. The macros are not self-validating; they only provide bit placement.

Visible macro families include:

- `GCVM_CONTEXT[2-15]_CNTL`: context enable, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute protection faults. Context 2 is partial at the start; contexts 3-15 are complete in this chunk.
- `GCVM_CONTEXTS_DISABLE`: individual `DISABLE_CONTEXT_0` through `DISABLE_CONTEXT_15` bits.
- `GCVM_INVALIDATE_ENG[0-17]_SEM`: one-bit invalidation engine semaphores.
- `GCVM_INVALIDATE_ENG[0-17]_REQ`: per-VMID invalidation request bitmap, flush type, L2 PTE/PDE0/PDE1/PDE2 invalidation controls, L1 PTE invalidation, protection-fault status-address clearing, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENG[0-17]_ACK`: per-VMID invalidation acknowledgement bitmap plus semaphore acknowledgement.
- `GCVM_INVALIDATE_ENG[0-17]_ADDR_RANGE_LO32/HI32`: invalidate address range low/high fields.
- `GCVM_CONTEXT[0-15]_PAGE_TABLE_{BASE,START,END}_ADDR_{LO32,HI32}`: low/high address pieces for context page table base and valid virtual address range boundaries.
- `GCMC_VM_*` and `GCMC_SHARED_VIRT_RESET_*`: VM northbridge MMIO/aperture, framebuffer/AGP/system aperture, memory top, cacheable DRAM, reset, HBM lock/window, and L1 TLB control fields.
- `GCEA_DRAM_*`: read/write client-to-group maps, group-to-VC maps, lazy request accumulation, CAM depth/reorder controls, page burst limits, and priority aging/queuing/fixed/urgency/quantum threshold controls.
- `GCEA_ADDRNORM*`, `GCEA_ADDRDEC*`, and `GCEA_ADDRDECDRAM*`: address range normalization, interleave/channel/die/socket selection, DRAM hole/NP2 channel config, bank/misc decode, XOR hash selection, harvest controls, base/mask/config/select/column/RM fields for chip-select address decoding.

## Control Flow

There is no direct runtime control flow in this chunk. The implied hardware programming flows are encoded by register groupings:

- VM context setup code writes context control fields, page-table base addresses, and start/end ranges before enabling address translation for a VMID/context.
- Fault policy setup uses the per-context protection fault interrupt/default bits to decide which page-fault classes interrupt and what default behavior hardware applies.
- TLB invalidation flows acquire or observe an invalidation engine semaphore, program optional address range registers, write a per-VMID request with selected L1/L2/PDE flush fields, then poll or wait for the matching ACK bits.
- Shared VM/aperture setup programs MMIO, framebuffer, AGP, system aperture, cacheable DRAM, local HBM, and L1 TLB controls as part of early GPU memory-management initialization.
- GCEA memory scheduling setup maps clients to groups and groups to virtual channels, then tunes read/write request accumulation, CAM depth, reorder limits, page burst bounds, and priority coefficients.
- GCEA address decode setup establishes normalized address ranges, DRAM hashing, harvest windows, chip-select base/mask/config values, and bank/row/column/RM bit selectors.

## State Represented

The chunk models hardware register state as compile-time constants:

- VM context state: enable/disable status, page table depth, block size, retry policy, fault interrupt/default policy, page table base address, and start/end range.
- TLB invalidation state: engine semaphore ownership, per-VMID request and acknowledgement masks, selected flush scope, clear-fault-status command bit, 4K-only mode, and low/high address range bounds.
- Aperture and memory window state: MMIO base/limit, top-of-DRAM values, framebuffer offset/location, AGP range, system aperture low/high/default addresses, cacheable DRAM range, local HBM range and lock, and virtual reset request bits for VF/PF contexts.
- L1 TLB state: enable, system access mode, unmapped system aperture access behavior, advanced driver model enable, ECO bits, and memory type.
- DRAM arbitration state: client grouping, group-to-virtual-channel routing, lazy accumulation thresholds/timeouts, CAM depths, reorder limits, page burst limits, priority aging, queuing, fixed, urgency, and quantum thresholds.
- Address normalization and decode state: range validity, legacy MMIO hole, interleave channel/die/socket counts, base/limit/offset addresses, DRAM hole control, NP2 channel config, bank group/row/column/bank counts, bank/row/column/RM selectors, chip-select enables, and address masks.
- Hash and harvest state: XOR enable bits and column/row/bank/chip-select XOR masks, bank harvest force controls, and harvest non-available address windows.

## Dependencies

This header segment depends on the broader AMDGPU generated-register ecosystem:

- Matching GC 10.1.0 offset/address definitions are required to pair these field masks with actual MMIO register addresses.
- Driver code must use the same naming convention and bitfield helpers to compose, update, and extract fields without corrupting adjacent bits.
- Correctness depends on the ASIC register specification and generator inputs that produced this file and its sibling address headers.
- Adjacent chunks are needed for full definitions of registers truncated at the line-range boundaries.

No C type, function, global variable, or local include dependency is introduced by this chunk itself.

## Risks

- The chunk starts mid-register: `GCVM_CONTEXT2_CNTL` is missing its comment and early shift definitions for `ENABLE_CONTEXT`, `PAGE_TABLE_DEPTH`, `PAGE_TABLE_BLOCK_SIZE`, and retry fields. A merged report must combine the previous chunk before treating context 2 as complete.
- The chunk ends mid-register: `GCEA_ADDRDEC1_ADDR_CFG_CS01` only shows three shift definitions here. Its remaining shifts and all masks continue in the next chunk.
- Many register blocks are mechanically repeated across contexts, invalidation engines, read/write paths, chip-select groups, and secondary chip-select groups. A generator mismatch or manual edit would compile but could target the wrong bit field at runtime.
- The macros do not encode access semantics. Names such as `REQ`, `ACK`, `SEMAPHORE`, `LOCK`, `RESET_REQ`, `CS_EN`, and `XOR_ENABLE` imply side effects or status behavior that must be confirmed in register documentation and consuming code.
- Address fields use mixed granularities and split low/high registers. Consumers must apply the correct address alignment and unit semantics; the masks alone do not state whether values are byte, page, or larger-granularity addresses.
- TLB invalidation request programming is high risk because stale ACK bits, wrong VMID masks, or overly broad flush fields can cause hangs, stale translations, or unnecessary global invalidation.
- GCEA priority, hashing, harvest, and address decode fields directly affect memory routing and performance. Incorrect values may silently misroute memory accesses or degrade arbitration behavior.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require care with integer types and read-modify-write operations, especially in code that treats mask constants as signed longs on unusual build configurations.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `GCVM_CONTEXT2_CNTL` and to compare context 2 against contexts 3-15.
- Previous chunk: likely contains earlier GCVM context controls and should clarify whether context 0 and context 1 control fields mirror the visible context pattern.
- Next chunk: needed to complete `GCEA_ADDRDEC1_ADDR_CFG_CS01` and the remaining `GCEA_ADDRDEC1` decode register families.
- Next chunk: needed to see whether `GCEA_ADDRDEC1` mirrors the complete `GCEA_ADDRDEC0` base/mask/config/select/column/RM pattern visible in this chunk.
- External consumers: needed to determine which fields are written during initialization, which are polled, which are read-only status, which are write-one-to-clear/command bits, and whether reserved or unused bits must be preserved.
