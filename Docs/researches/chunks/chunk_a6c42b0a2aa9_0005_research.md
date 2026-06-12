# Chunk Research: chunk_a6c42b0a2aa9_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 9545-11977

## Scope And Role

This chunk is a generated AMD GPU register bitfield header segment for GC 9.4.3. It provides C preprocessor constants only: each register field is represented by a `__SHIFT` value and a matching `__MASK` value. There are no functions, structs, storage definitions, or executable control flow in this line range.

The chunk starts with the final masks for `UTCL2_CE_ERR_STATUS_HI` from the preceding section, then defines several address blocks:

- `xcd0_gc_utcl2_vml2vcdec`: VM context control, VM invalidate engine sem/request/ack/address-range registers, and VM context page-table base/start/end address fields.
- `xcd0_gc_utcl2_vmsharedpfdec`: shared PF-side VM memory-controller aperture, DRAM, steering, HBM, XGMI, and clock-gating control fields.
- `xcd0_gc_utcl2_vmsharedvcdec`: VM framebuffer, AGP, system aperture, and L1 TLB control fields.
- `xcd0_gc_utcl2_l2tlbdec`: L2 TLB status and GPUVA/VMID translation-assist request/response fields.
- `xcd0_gc_tcdec`: texture/cache path controls and status registers, channel steering, address hashing, L1/L2 policy registers, EDC error reporting, TCI controls, and the beginning of TCC controls.

## API Surface

The API surface is macro constants consumed by AMDGPU register access code. Callers combine a field value with the `__SHIFT` macro and constrain or extract it with the `__MASK` macro, usually through existing AMD register helper macros elsewhere in the driver.

Major macro families visible here:

- `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`: repeated per-VMID context enable, page-table depth/block size, retry behavior, and fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, execute, and secure protection faults.
- `VM_CONTEXTS_DISABLE`: bit-per-context disable controls for VM contexts 0-15.
- `VM_INVALIDATE_ENG0` through `VM_INVALIDATE_ENG17`: per-engine semaphore, invalidate request, invalidate acknowledgment, and low/high address-range fields. Request fields include `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, invalidation selections for L2 PTEs/PDEs and L1 PTEs, protection-fault status address clearing, and request logging.
- `VM_CONTEXT0_PAGE_TABLE_*` through `VM_CONTEXT15_PAGE_TABLE_*`: low/high halves for page-directory base address and logical page start/end boundaries.
- `MC_VM_*` and `MC_SHARED_*`: memory aperture, framebuffer, AGP, top-of-DRAM, HBM, XGMI local framebuffer, host mapping, cacheable DRAM, and shared virtualization reset fields.
- `UTCL2_CGTT_CLK_CTRL`: clock-gating timing and override masks for UTCL2.
- `L2TLB_TLB0_STATUS` and `UTC_GPUVA_VMID_TRANSLATION_ASSIST_*`: L2 TLB status plus translation-assist request/response address, VMID/VFID, permission, memory-type, ACK/NACK, and metadata fields.
- `TCP_*`, `TC_CFG_*`, `TCI_*`, and `TCC_*`: texture cache invalidation/status/control, channel steering, cache address hash, L1/L2 load/store/atomic policy selection, volatile controls, uncorrectable/correctable EDC reporting, TCI clock/error-injection/status controls, and the start of TCC cache controls.

## Control Flow

There is no runtime control flow in this chunk. The apparent ordering is declarative and mirrors hardware register layout by address block and register name. The repeated register groups encode external hardware workflows that driver code can perform elsewhere:

- VM context setup: program per-context control fields, page-table base, and logical start/end ranges.
- VM invalidation: acquire/use per-engine semaphore, write request bits selecting VMIDs and cache levels to invalidate, then poll/read acknowledgment bits.
- Memory aperture setup: program framebuffer, AGP, system aperture, DRAM/HBM, and XGMI local-framebuffer bounds.
- Translation assist: write/read low/high request and response registers carrying GPU virtual address, VMID/VFID, permissions, and ACK/NACK metadata.
- Texture/cache control: invalidate TCP, observe busy bits, configure steering/hash/policy behavior, and inspect EDC status registers.

These workflows are inferred from field names and register grouping; the actual sequencing is outside this chunk.

## State And Data Model

The only state represented directly is hardware register state addressed by generated macro names. Important state categories include:

- Per-VM context state: enable/disable bits, page-table depth/block size, retry policy, and protection-fault interrupt/default behavior.
- Page-table address state: 64-bit page-directory base split into LO32/HI32 fields and 36-bit logical page start/end ranges split into LO32 plus HI4 fields.
- VM invalidation state: 18 invalidate engines, each with a 1-bit semaphore, 16-bit per-VMID request/ack bitsets, flush type, invalidate level selectors, address range registers, and log/clear controls.
- Memory-controller aperture state: MMIO base/limit, framebuffer offsets, system aperture default physical address, cacheable DRAM windows, local HBM windows, XGMI local framebuffer region/size, and host mapping mode.
- Fault/error state: EDC high/low registers for TCP and TCI include valid flags, address metadata, memory IDs, ECC/parity flags, error info, UE/CE/FED counters, and poison/reserved fields.
- Cache/TLB state: TLB busy/parity bits, TCP busy subunits, TCI busy state, cache policy tables, channel steering nibbles, address-hash selectors, FIFO credits/depths, and clock-gating/repeater control fields.

## Dependencies

This header segment depends on the broader generated AMDGPU register-header convention:

- Matching register offset definitions are expected in related `*_offset.h` or same-family headers; this file only supplies masks and shifts.
- Driver code depends on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming scheme for compile-time register programming.
- The `L` suffix on masks makes these C integer constants suitable for existing kernel/AMDGPU macro expressions, but call sites must still use types wide enough for full 32-bit masks such as `0xFFFFFFFFL` and `0xFF000000L`.
- Hardware meaning, legal values, reset defaults, side effects, and ordering requirements are not described here; they are defined by the ASIC register specification and by call-site logic in other chunks/files.

## Risks And Edge Cases

- The chunk is highly repetitive. Manual edits risk copy/paste errors across per-context or per-engine families; generated provenance should be preserved.
- Many registers are split into low/high pieces. Callers must combine shifts/masks with the correct register half, especially page-directory base, logical page ranges, system aperture default physical address, and translation-assist addresses.
- Invalidation registers expose bitsets for VMID selection and multiple cache levels. Incorrect composition can leave stale translations or clear/log fault state unexpectedly.
- Several fields use full-register masks (`0xFFFFFFFFL`) or high-bit masks (`0x80000000L`, `0xFF000000L`). Signedness assumptions in consumers can cause bugs if values are stored in signed or too-small types.
- Reserved fields are exposed in EDC registers. Consumers should avoid writing reserved bits unless the surrounding driver code explicitly preserves or masks them.
- This chunk does not define register offsets or access permissions; using these masks with the wrong address-block offset would compile but program unrelated hardware state.

## Unresolved Cross-Chunk References

- Lines 9545-9546 contain only trailing `UTCL2_CE_ERR_STATUS_HI` masks. The corresponding register comment and earlier fields are in the previous chunk.
- The `xcd0_gc_utcl2_vml2vcdec` block likely began before this chunk with additional UTCL2 or VM registers; only the portion from `VM_CONTEXT0_CNTL` onward is visible here.
- The actual register offsets for all names in this chunk are outside this slice, likely in a companion offset header or earlier/later generated sections.
- The chunk ends at `TCC_CTRL2__TCC_EA0_WRREQ_FGCG_DISABLE_MASK`; remaining `TCC_CTRL2` fields and subsequent TCC register definitions continue in the next chunk.
- Runtime users of these macros are not visible here, so write ordering, polling loops, reset behavior, and legal enumerated field values remain unresolved.
