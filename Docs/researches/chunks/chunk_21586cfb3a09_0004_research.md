# Chunk Research: chunk_21586cfb3a09_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`  
Line range: 7197-9657

## Scope

This chunk is a generated AMD GFX9.1 register field mask header section. It contains only C preprocessor constants, not executable functions. The visible API surface is the set of `#define` symbols for register field shifts and masks, using the naming convention:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position of a field.
- `<REGISTER>__<FIELD>_MASK` for the corresponding bit mask.

Within this line range there are 2,129 macro definitions: 1,063 shift definitions and 1,066 mask definitions. The small mismatch is expected because the chunk begins in the middle of `VM_CONTEXT9_CNTL` mask definitions and ends in the middle of `GCEA_IO_RD_PRI_FIXED`.

## APIs And Register Blocks

The chunk starts with the final protection-fault masks for `VM_CONTEXT9_CNTL`, then defines complete repeated `VM_CONTEXT10_CNTL` through `VM_CONTEXT15_CNTL` layouts. Each context control register exposes fields for context enable, page-table depth and block size, retry behavior, and interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute protection faults.

`VM_CONTEXTS_DISABLE` provides one bit per VM context, `DISABLE_CONTEXT_0` through `DISABLE_CONTEXT_15`, with matching shifts and masks.

`VM_INVALIDATE_ENG0` through `VM_INVALIDATE_ENG17` are represented as repeated invalidation-engine register groups:

- `*_SEM` exposes the semaphore field.
- `*_REQ` exposes `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, `INVALIDATE_L2_PTES`, `INVALIDATE_L2_PDE0`, `INVALIDATE_L2_PDE1`, `INVALIDATE_L2_PDE2`, and `INVALIDATE_L1_PTES`.
- `*_ACK` exposes `PER_VMID_INVALIDATE_ACK` and `PAGE_INVALIDATE_SIZE`.
- `*_ADDR_RANGE_LO32` exposes `END_ADDR` and `START_ADDR`.
- `*_ADDR_RANGE_HI32` exposes the high address bits.

`VM_CONTEXT0` through `VM_CONTEXT15` page-table address registers are covered for base, start, and end addresses. Each has low and high 32-bit halves, with a single address field per register. These macros are intended to be paired with the register offset definitions from companion GC register headers.

The chunk then enters memory-controller VM shared blocks:

- `gc_utcl2_vmsharedpfdec`: `MC_VM_NB_MMIOBASE`, `MC_VM_NB_MMIOLIMIT`, PCI control/arbitration, top-of-DRAM, framebuffer offset, system aperture default address, steering, shared virtual reset, memory power light sleep, cacheable DRAM range, APT control, and local HBM range/lock controls.
- `gc_utcl2_vmsharedvcdec`: framebuffer location, AGP top/bottom/base, system aperture low/high address, and `MC_VM_MX_L1_TLB_CNTL`.

The final and largest part is `gc_ea_gceadec`, covering GCEA DRAM and IO routing/arbitration/address decode:

- DRAM and IO client-to-group maps: `GCEA_DRAM_RD_CLI2GRP_MAP0/1`, `GCEA_DRAM_WR_CLI2GRP_MAP0/1`, `GCEA_IO_RD_CLI2GRP_MAP0/1`, and `GCEA_IO_WR_CLI2GRP_MAP0/1`, mapping client IDs to 2-bit groups.
- DRAM group-to-VC maps: `GCEA_DRAM_RD_GRP2VC_MAP` and `GCEA_DRAM_WR_GRP2VC_MAP`.
- DRAM lazy and CAM controls: `GCEA_DRAM_RD_LAZY`, `GCEA_DRAM_WR_LAZY`, `GCEA_DRAM_RD_CAM_CNTL`, and `GCEA_DRAM_WR_CAM_CNTL`.
- DRAM page burst and priority controls: age, queueing, fixed, urgency, and quantized priority registers for read and write paths.
- Address normalization and decode: `GCEA_ADDRNORM_*`, `GCEA_ADDRDEC_BANK_CFG`, `GCEA_ADDRDEC_MISC_CFG`, DRAM address hash registers, harvest enable, `GCEA_ADDRDEC0_*`, and `GCEA_ADDRDEC1_*`.
- IO arbitration controls near the end: combine flush timers, group burst limits, read/write priority age and queueing, and the beginning of read fixed-priority coefficients.

## Control Flow

There is no runtime control flow in this chunk. The practical control relationship is compile-time: driver code includes this header and uses the macros to compose or decode MMIO register values. The apparent sequencing is the hardware register order emitted by AMD's generated register database.

Repeated blocks establish implicit control patterns used elsewhere:

- VM context setup code can apply the same bit layout across contexts 10-15 and the earlier/later context blocks in adjacent chunks.
- VM invalidation code can program one of 18 invalidate engines by selecting the matching `VM_INVALIDATE_ENGn_*` symbol family.
- VM address setup code can combine low/high halves for base, start, and end page-table addresses.
- Memory/GCEA setup code can tune DRAM or IO arbitration by writing client grouping, priority aging, queueing, fixed, urgency, burst, and address decode fields.

## State

The state represented here is hardware state, not software-owned variables:

- VM context state includes enablement, page table shape, fault handling, and page-table address ranges.
- VM invalidation state includes per-VMID request/acknowledge bits, flush type, L1/L2 invalidation controls, and address range bounds.
- MC VM state includes MMIO and framebuffer apertures, AGP aperture bounds, cacheable DRAM ranges, HBM/local memory aperture ranges, reset request flags, and TLB control fields.
- GCEA state includes DRAM/IO client routing, virtual channel selection, arbitration aging coefficients, queueing/fixed/urgency coefficients, quantized priority coefficients, address normalization, address decode, bank/hash selection, chip-select masks, and harvest enable fields.

All constants are untyped preprocessor integer literals, mostly with an `L` suffix. Callers must provide correct register access ordering, synchronization, and hardware-family gating.

## Dependencies

This chunk depends on the surrounding generated header contract:

- Register offset or index macros are expected in related `gc_9_1_*` headers; this file only defines field masks and shifts.
- Adjacent chunks define preceding and following parts of repeated register families, including the beginning of `VM_CONTEXT9_CNTL` before line 7197 and the rest of `GCEA_IO_RD_PRI_FIXED` and later IO priority registers after line 9657.
- Consumers usually depend on common AMDGPU register helper macros or idioms that combine shift/mask constants with values before MMIO writes.
- Hardware semantics are external to this header. The field names reveal intent, but valid value ranges, programming order, and side effects come from the GC 9.1 register specification and AMDGPU driver logic.

## Risks

Because this is a generated mask header, the main risk is silent mismatch with the actual hardware register definition. Incorrect shifts or masks can cause writes to affect adjacent fields, disable VM contexts, mishandle page faults, invalidate the wrong VMID/range, or misconfigure memory address decoding.

The repeated context and invalidation-engine families are visually easy to skim but mechanically fragile. A single off-by-one engine number, context number, or `LO32`/`HI32` pairing error in consumer code would compile cleanly while targeting the wrong hardware register field.

Address-related fields are especially sensitive: VM page-table base/start/end, MC aperture, HBM range, address-normalization, address-mask, and chip-select decode constants can affect GPU memory visibility and isolation. Any consumer code should use the paired `_MASK` and `__SHIFT` symbols consistently instead of hard-coded literals.

Some mask names include repeated words from the generator, such as `TYPE_MASK_MASK` and `QUEUE_MASK_MASK` in address decode controls. These are valid generated names but can be confused with an accidental double suffix during manual maintenance.

The chunk boundary itself creates partial data: `VM_CONTEXT9_CNTL` has only five tail mask macros here, and `GCEA_IO_RD_PRI_FIXED` has only the first two mask definitions visible. A merged per-file report must reconcile these partial blocks with adjacent chunk reports.

## Unresolved Cross-Chunk References

- Lines before 7197 contain the start of `VM_CONTEXT9_CNTL`, including its field shifts and earlier masks.
- Lines after 9657 contain the remaining `GCEA_IO_RD_PRI_FIXED` masks, the write fixed-priority block, urgency blocks, and likely additional GCEA/GC register families.
- Register address definitions for the named registers are not present in this chunk and must be researched in companion GC 9.1 register offset headers.
- Actual driver uses of these symbols are outside this header. Cross-file research is needed to identify which AMDGPU initialization, VM fault, TLB invalidation, memory-controller, and GCEA configuration paths consume each register family.
