# Chunk Research: chunk_a3669d334faa_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope

This chunk is the opening slice of the generated SDMA5 4.2.2 shift/mask header. It contains the AMD MIT-style license, opens the `_sdma5_4_2_2_SH_MASK_HEADER` include guard, and defines C preprocessor constants for bit positions and masks in the `sdma5_sdma5dec` register block.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible definitions cover public SDMA5 control/status registers, virtualization and VM context fields, generated context/public register-type bitmaps, SDMA engine control fields, UTCL1/XNACK/status/performance/IOV fields, the complete GFX and PAGE queue field groups, complete RLC0 through RLC4 queue field groups, and most of the RLC5 queue field group. The chunk ends on the `//SDMA5_RLC5_MIDCMD_CNTL` register marker; the actual field definitions for that register begin after this requested range.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `SDMA5_<REGISTER>__<FIELD>__SHIFT` and `SDMA5_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define the least-significant bit position for a field. Matching `_MASK` constants define the field's raw register mask.
- Lines 1-2570 contain 2,123 `#define` directives. Excluding the include guard, the visible register-field API contains 1,061 shift macros and 1,061 mask macros.
- Most fields are 32-bit register fields represented with hex constants ending in `L`, including full-width data/address masks such as `0xFFFFFFFFL`.
- Several low-address fields encode address alignment through nonzero shifts and low-bit-cleared masks, for example `*_ADDR_LO__ADDR__SHIFT 0x2` with `0xFFFFFFFCL`, IB base low address fields shifted by `0x5`, and IB read/offset fields shifted by `0x2`.

Major visible register families include:

- Microcode, VM, virtualization, and context-map registers: `SDMA5_UCODE_ADDR/DATA`, `SDMA5_VM_CNTL`, `SDMA5_VM_CTX_LO/HI/CNTL`, `SDMA5_ACTIVE_FCN_ID`, `SDMA5_VIRT_RESET_REQ`, `SDMA5_VF_ENABLE`, `SDMA5_CONTEXT_REG_TYPE0..3`, and `SDMA5_PUB_REG_TYPE0..3`.
- Global SDMA controls and status: `SDMA5_MMHUB_CNTL`, `SDMA5_POWER_CNTL`, `SDMA5_CLK_CTRL`, `SDMA5_CNTL`, `SDMA5_CHICKEN_BITS`, `SDMA5_GB_ADDR_CONFIG`, `SDMA5_PROGRAM`, `SDMA5_STATUS_REG`, `SDMA5_STATUS1_REG`, `SDMA5_STATUS2_REG`, `SDMA5_STATUS3_REG`, freeze/phase quantum registers, EDC counters/config, atomic preop registers, F32 control/counter, CRD, ULV, error log, and dummy registers.
- UTCL1 and memory-translation diagnostics: `SDMA5_UTCL1_CNTL`, watermarks, read/write status, invalidation registers, read/write XNACK vectors, timeout, page fields, physical address low/high, and relaxed-ordering LUT fields.
- Performance and violation logging: `SDMA5_PERFMON_CNTL`, perf counter results, tag delay range, `SDMA5_GPU_IOV_VIOLATION_LOG`, `SDMA5_GPU_IOV_VIOLATION_LOG2`, and EA double-bit address fields.
- Queue/register contexts: repeated GFX, PAGE, RLC0, RLC1, RLC2, RLC3, RLC4, and partial RLC5 groups define ring buffer control/base/read/write pointers, writeback/polling controls, IB controls and addresses, context status, doorbell state, watermark, CSA address, preempt, AQL control, minor pointer update, mid-command data registers, and mid-command control fields where complete.

## Control Flow

There is no runtime control flow in this chunk. These macros participate in control flow indirectly through macro expansion in SDMA driver code.

Typical consuming flow:

1. A source file includes `sdma5_4_2_2_offset.h` for register offsets and this `sdma5_4_2_2_sh_mask.h` for fields.
2. Code builds a register address with an offset macro such as `mmSDMA5_RLC0_RB_CNTL` and an address helper such as `SOC15_REG_OFFSET(...)`.
3. Code reads, writes, or updates fields using AMD register helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`, which paste the register and field names into this header's `__SHIFT` and `_MASK` macros.
4. The resulting values program SDMA engine state, queue state, VM behavior, doorbells, interrupts/status reporting, power/clock controls, or diagnostic/performance paths.

The chunk therefore changes runtime behavior only through compile-time constants. A wrong shift or mask can preserve compilation while changing which bits are written or decoded in hardware.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants describe hardware register layout for SDMA5, especially bitfield packing and extraction.
- Consumer-visible state includes SDMA microcode access, VM context state, virtual-function/PF state, context save/restore register maps, ring buffer and IB queue state, doorbell enable/capture state, write pointer polling and writeback state, preemption state, AQL packet stepping, UTCL1 translation/XNACK state, power/clock gating state, status/error/EDC state, and performance counters.
- Field widths and alignment masks are part of the hardware contract. For example, queue addresses, pointer offsets, VMIDs, outstanding read/write watermarks, XNACK vectors, and context-status exception fields all rely on preserving exact masks.
- Repeated queue blocks have intentionally parallel field layouts across `GFX`, `PAGE`, and `RLC0..RLC5` prefixes; callers can select different engines/queues while applying the same conceptual field operations.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` includes this header together with `sdma5/sdma5_4_2_2_offset.h` and sibling SDMA instance headers. It uses SDMA offsets in golden settings, register lists, address calculations, and SDMA queue/control programming paths.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c` includes this header and the matching offset header while deriving SDMA engine/RLC register bases for Arcturus KFD queue handling.
- The matching register offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_offset.h`; this chunk supplies fields but not register addresses.
- Sibling generated SDMA headers for `sdma0` through `sdma7` define comparable fields for other SDMA instances. Some consumers use SDMA0 field names for common layouts while using per-engine offsets for addressing, so SDMA5 naming still has to stay consistent with the instance family.
- Register access depends on AMDGPU SOC15 and register-field helpers such as `SOC15_REG_OFFSET`, `RREG32`, `WREG32`, `REG_SET_FIELD`, `REG_GET_FIELD`, and golden-register macros.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A changed mask or shift can silently write the wrong hardware bits, decode status incorrectly, or corrupt queue programming.
- Field macro names are API, not decoration. Token-pasting helpers require the exact `SDMA5_REGISTER__FIELD__SHIFT` and `SDMA5_REGISTER__FIELD_MASK` spelling.
- Each visible field should have a matching shift and mask. In this requested range the field macro counts are balanced, but the final visible register marker `SDMA5_RLC5_MIDCMD_CNTL` has no local fields because its definitions are in the next chunk.
- Repeated queue groups must remain layout-consistent across `GFX`, `PAGE`, and RLC queues where the hardware contract says they are parallel. Copying a field from one group into another with the wrong prefix or mask could compile but affect the wrong queue state.
- Address and pointer fields carry alignment assumptions in their low-bit masks. Expanding or shrinking those masks risks passing unaligned queue, CSA, IB, doorbell, or writeback addresses to hardware.
- Reserved fields are still defined and sometimes cover large parts of registers. Consumers and validators must not assume every named field is intended for normal software writes.
- The include guard opens in this chunk but closes after line 2570, so this range is not a standalone compilable header.
- The file appears generated; manual edits are high-risk unless backed by an authoritative register database update or a documented hardware correction.

## Unresolved Cross-Chunk References

- The rest of `sdma5_4_2_2_sh_mask.h` after line 2570 contains the field definitions for `SDMA5_RLC5_MIDCMD_CNTL`, the remaining RLC6/RLC7 queue groups, and the closing `#endif`.
- Absolute register addresses require `sdma5_4_2_2_offset.h` and SOC15 base-address data; this chunk only provides bit positions and masks.
- Runtime semantics are implemented outside this header in AMDGPU SDMA and KFD code. This chunk does not show how each field value is chosen, sequenced, or validated.
- The hardware generator/source database that explains reserved fields, register gaps, repeated layouts, and SDMA5-specific differences from sibling SDMA instances is not visible in this chunk.
