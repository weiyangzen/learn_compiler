# Chunk Research: chunk_7ed0b22c8bec_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_sh_mask.h`
Line range: 1-2426

## Scope and Role

This chunk is the opening portion of an AMDGPU MMHUB 4.2.0 register bitfield mask header. It starts with the MIT-style AMD copyright/license block, establishes the include guard `_mmhub_4_2_0_SH_MASK_HEADER`, and exports generated preprocessor constants for MMHUB register field shifts and masks.

The visible content is declarative rather than executable C: it has no functions, structs, enums, loops, or branches. Its API surface is a large set of `#define` symbols named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, grouped by comments that identify hardware address blocks and register names. Within lines 1-2426 there are 2141 visible `#define` directives: 1073 shift constants, 1067 mask constants, and the include-guard definition.

## Visible APIs and Exports

- Header contract:
  - `_mmhub_4_2_0_SH_MASK_HEADER` protects the generated definitions from duplicate inclusion.
  - The file is intended to be paired with MMHUB 4.2.0 register offset headers and AMDGPU register access macros in other files.
- `mmhub_dagb_dagbdec` exports DAGB control fields for `DAGB0_CNTL_MISC2` and `DAGB1_CNTL_MISC2`, including busy override, swap control, return FIFO performance, and fine-grain clock-gating disable bits.
- `mmhub_mm_cane_mmcanedec` exports `MM_CANE_ICG_CTRL` soft override bits for internal request/return/register/SDPM paths.
- `mmhub_mmutcl2_mmvmsharedpfdec` exports default aperture physical page-number fields, UTCL2 clock-gating timing/control fields, active VF/VFID reporting, UTCL2 busy control, and group return fault status.
- `mmhub_mmutcl2_mmvml2pfdec` is the largest early block. It exports MMVM L2 cache/control/status fields, dummy page fault address/control fields, invalidate control, protection fault control/status/address/default-address fields, identity aperture and physical offset fields, group real-time class bits, reserved client ID bank-selection controls, parity controls, clock-gating controls, PTE cache dump selectors, bank select masks, credit-safety controls, and IH poison interrupt controls.
- Performance counter blocks export low/high counter result fields and configuration fields:
  - `mmhub_mmutcl2_mmvml2prdec` for `MMMC_VM_L2_PERFCOUNTER_*` and `MMUTCL2_PERFCOUNTER_*` readback registers.
  - `mmhub_mmutcl2_mmatcl2prdec` for `MM_ATC_L2_PERFCOUNTER_*` readback registers.
  - `mmhub_mmutcl2_mmvml2pldec` for `MMMC_VM_L2_PERFCOUNTER0_CFG` through `15_CFG`, result control, and `MMUTCL2_PERFCOUNTER0_CFG` through `3_CFG` plus result control.
  - `mmhub_mmutcl2_mmatcl2pldec` for `MM_ATC_L2_PERFCOUNTER0_CFG`, `1_CFG`, and result control.
- `mmhub_mmutcl2_mmvmsharedvcdec` exports frame-buffer, AGP, system-aperture, and MX L1 TLB control bitfields.
- `mmhub_mmutcl2_mmvml2vcdec` begins the virtual context programming block. Lines 923-2426 cover:
  - `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`, all sharing the same context enable, page table depth/block size, retry behavior, and default/interrupt enable bits for range, dummy page, PDE0, valid, read, write, execute, and secure protection faults.
  - `MMVM_CONTEXTS_DISABLE`, with one disable bit per context 0-15.
  - `MMVM_INVALIDATE_ENG0_SEM` through `MMVM_INVALIDATE_ENG17_SEM`, each exporting a single semaphore bit.
  - `MMVM_INVALIDATE_ENG0_REQ` through `MMVM_INVALIDATE_ENG17_REQ`, each exporting VMID invalidation request mask fields plus flush type, L2 PTE/PDE invalidation controls, L1 PTE invalidation, protection-fault-status clear, request logging, 4K-only invalidation, and PDE3 invalidation.
  - `MMVM_INVALIDATE_ENG0_ACK` through `MMVM_INVALIDATE_ENG17_ACK`, each exporting VMID invalidation acknowledgment and semaphore bits.
  - `MMVM_INVALIDATE_ENG0_ADDR_RANGE_*` through `ENG17_ADDR_RANGE_*`, exporting low/high logical page address range fields and the low `S_BIT`.
  - Context page table base address fields begin at line 2347 and are visible through `MMVM_CONTEXT13_PAGE_TABLE_BASE_ADDR_LO32` at line 2426.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control flow is the include guard:

- On first inclusion, `_mmhub_4_2_0_SH_MASK_HEADER` is defined and all visible register field constants become available to the translation unit.
- On subsequent inclusion, the guard suppresses duplicate macro definitions.

The implied consumer control flow lives outside this file. Driver code will typically combine these macros with register offsets and read-modify-write helpers: masks select affected bits, shifts position field values, and repeated engine/context register names allow loops or tables in C code to target matching hardware lanes.

## State and Data Model

- The chunk stores no C runtime state. All state is encoded as preprocessor constants representing hardware register layouts.
- Every register field is represented by a shift value and, normally, a mask value. Full-width fields use masks such as `0xFFFFFFFFL`; narrow fields use appropriately shifted literal masks.
- The constants describe MMHUB hardware state categories:
  - Clock and power management: CGTT on/off delays, hysteresis, light-sleep disable bits, CGLS disable bits, busy override bits, and fine-grain clock-gating off controls.
  - Virtual memory and translation: L2 cache enable/configuration, PDE/PTE cache behavior, L1 TLB behavior, context page table controls, identity apertures, system/FB/AGP apertures, and VMID/VFID reporting.
  - Fault handling: dummy page faults, protection fault control, retry/no-retry interrupt routing, fault status fields including CID/RW/ATOMIC/VMID/VF/VFID, fault addresses, and default page addresses.
  - Invalidation machinery: per-engine semaphores, VMID invalidation request bits, acknowledgment bits, and address-range fields.
  - Diagnostics and performance: parity controls/status, cache dump selectors, performance counter select/mode/enable/clear controls, result controls, and credit safety update fields.
- Repeated arrays are represented by individually named macros instead of C arrays or tables. Examples include 16 contexts, 18 invalidation engines, 16 VM L2 performance counters, and 32 group real-time class bits.

## Dependencies and Integration Points

- This header depends only on the C preprocessor; it includes no other files in the visible range.
- It is expected to be consumed by AMDGPU kernel code under `drivers/gpu/drm/amd`, especially MMHUB/GMC code that programs MMHUB 4.2.0 registers.
- The field masks are useful only when paired with matching register address definitions, likely from a sibling `mmhub_4_2_0_offset.h` or related ASIC register headers.
- Consumers also depend on common AMDGPU bitfield helpers or local idioms for composing register values, such as shifting values by `__SHIFT`, masking with `_MASK`, and writing through MMIO register access wrappers.
- The names and bit positions are hardware ABI: they must match AMD's generated register database and the actual MMHUB 4.2.0 silicon/register specification.

## Risks and Invariants

- Macro naming is the API. Renaming or removing a symbol can break any driver code that includes this generated header.
- Shift/mask consistency is critical. A field's mask must align with its shift and width; otherwise callers can silently program the wrong hardware bits.
- Some visible registers have shift definitions without all corresponding masks in this chunk. For example, `DAGB*_CNTL_MISC2__DAGB_BUSY_OVERRIDE__SHIFT` and `DISABLE_MCA_INTR_REQ_FGCG__SHIFT` appear without visible masks. This may be intentional generated output or may rely on masks elsewhere, but consumers expecting one mask per shift would fail.
- Literal suffix and width matter. Masks use `L`, and full-width masks such as `0x80000000L` or `0xFFFFFFFFL` can interact with signedness differently across C expressions if consumers do not cast or use unsigned register helpers consistently.
- Repeated context and invalidation-engine definitions are highly mechanical. A single copy/paste or generator error in one engine/context would be hard to notice by inspection but could break only one VM context or invalidation lane.
- This header exposes raw hardware controls for cache invalidation, fault routing, clock gating, parity injection, and page table setup. Incorrect values in consumers can cause GPU hangs, missed fault interrupts, stale translations, or invalid memory access behavior.
- Because this is a generated-style header, manual edits would be risky unless regenerated from the same authoritative register source.

## Unresolved Cross-Chunk References

- The source file has 3013 lines, and this chunk ends at line 2426 before the header guard is closed.
- The visible range ends immediately after `MMVM_CONTEXT13_PAGE_TABLE_BASE_ADDR_LO32__PAGE_DIRECTORY_ENTRY_LO32_MASK`; the paired `MMVM_CONTEXT13_PAGE_TABLE_BASE_ADDR_HI32`, context 14/15 page table base fields, page table start/end fields, and later MMVM/MMHUB register definitions continue after this chunk.
- The final `#endif` for `_mmhub_4_2_0_SH_MASK_HEADER` is outside this chunk, so full include-guard closure must be verified in a later chunk.
- The file does not show its consumers. Cross-file research is needed to identify which AMDGPU MMHUB 4.2.0 code paths write these masks, which fields are used during GPU init/reset, and which fields are currently unused generated definitions.
- The chunk does not include register offsets, only field masks/shifts. Correct address/mask pairing depends on sibling generated headers and driver access macros outside this chunk.
