# Chunk Research: chunk_8d9b138082e4_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope

This chunk covers the opening 2570 lines of a generated AMDGPU SDMA6 register shift/mask header. It starts with the MIT-style AMD copyright block, the include guard `_sdma6_4_2_2_SH_MASK_HEADER`, and the `sdma6_sdma6dec` address block comment, then exports preprocessor constants for SDMA6 public registers, global control/status registers, UTCL1/MMU-related registers, performance/error registers, and queue-context register families through the beginning of the `SDMA6_RLC5_MIDCMD_CNTL` block.

The chunk is declarative only: it contains no C functions, structs, enums, runtime code, or include directives. Its observable API is the set of `#define` macros named in the pattern `SDMA6_<REGISTER>__<FIELD>__SHIFT` and `SDMA6_<REGISTER>__<FIELD>_MASK`.

## Exported API Surface

The exported symbols are C preprocessor macros that describe bit positions and masks for 32-bit SDMA6 registers. Downstream code is expected to combine these with matching offset-register macros from `sdma6_4_2_2_offset.h` and common AMDGPU register helpers such as field insert/extract macros.

Major macro groups in this chunk:

- Header guard: `_sdma6_4_2_2_SH_MASK_HEADER`.
- Microcode and VM access: `SDMA6_UCODE_ADDR`, `SDMA6_UCODE_DATA`, `SDMA6_VM_CNTL`, `SDMA6_VM_CTX_LO`, `SDMA6_VM_CTX_HI`, `SDMA6_VM_CTX_CNTL`, `SDMA6_ACTIVE_FCN_ID`, `SDMA6_VIRT_RESET_REQ`, and `SDMA6_VF_ENABLE`.
- Register classification maps: `SDMA6_CONTEXT_REG_TYPE0` through `TYPE3` and `SDMA6_PUB_REG_TYPE0` through `TYPE3`, whose fields map individual SDMA6 registers to context/public register type bitmaps.
- Global/public control and status: `SDMA6_MMHUB_CNTL`, `SDMA6_CONTEXT_GROUP_BOUNDARY`, `SDMA6_POWER_CNTL`, `SDMA6_CLK_CTRL`, `SDMA6_CNTL`, `SDMA6_CHICKEN_BITS`, address-config registers, read-pointer fetch registers, program stream, status registers, burst control, phase quantum registers, EDC/ECC controls, IDs, version fields, atomic controls, timeout/page controls, power-idle controls, relaxed-ordering LUT, physical address logging, performance counters, credit controls, IOV violation logs, ULV controls, and DBIT address data/index fields.
- UTCL1 address-translation state: `SDMA6_UTCL1_CNTL`, `SDMA6_UTCL1_WATERMK`, `SDMA6_UTCL1_RD_STATUS`, `SDMA6_UTCL1_WR_STATUS`, invalidation and XNACK registers, timeout, and page fields.
- Queue/context register families for `GFX`, `PAGE`, and `RLC0` through most of `RLC5`. Each family repeats a common set of register definitions for ring buffer control/base/read pointer/write pointer, write-pointer polling, indirect-buffer control/base/size, skip count, context status, doorbell state/log/offset, watermarks, CSA address, IB sub-remaining, preempt, dummy registers, AQL control, minor pointer update, mid-command data registers, and mid-command control.

Representative repeated queue fields include:

- Ring buffer control fields: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `RB_PRIV`, and `RB_VMID`.
- Ring/IB address alignment fields: many low address masks start at shift `0x2` or `0x5`, reflecting required address alignment in the register field.
- Doorbell fields: `ENABLE` at bit 28 and `CAPTURED` at bit 30 for the queue family doorbell registers.
- Context status fields: `SELECTED`, `IDLE`, `EXPIRED`, multi-bit `EXCEPTION`, `CTXSW_ABLE`, `CTXSW_READY`, `PREEMPTED`, and `PREEMPT_DISABLE`.
- Mid-command fields: data registers expose full 32-bit payload masks; control registers use `DATA_VALID`, `COPY_MODE`, multi-bit `SPLIT_STATE`, and `ALLOW_PREEMPT`.

## Control Flow

There is no runtime control flow. The only compile-time control is the include guard:

- Lines 21-22 begin the guard.
- The closing `#endif` is outside this chunk near the end of the full file.

All other lines in the chunk are comments and macro definitions. Any behavioral control flow is in consumers that use these constants to program SDMA6 registers.

## State Model

The header does not own mutable software state. It describes hardware-visible state encoded in SDMA6 register fields:

- Microcode upload state through `UCODE_ADDR`, `UCODE_DATA`, and checksum/counter fields.
- VM and virtualization state through VM context address/control, active function ID, virtual reset request, VF enable, IOV violation logs, and VMID/privilege bits in queue control registers.
- Engine activity/idle state through `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, UTCL1 status fields, semaphore/interrupt idle/stall bits, and context status bits.
- Ring-buffer and indirect-buffer queue state through base addresses, read/write pointers, polling controls, AQL controls, doorbell controls/logs, context-save addresses, and preemption/mid-command state.
- Reliability and error state through EDC config/counters, ECC interrupt enable, DBIT address capture, error logs, and page fault/null fields.
- Performance and scheduling state through phase quantum registers, burst control, watermarks, relaxed ordering LUT, performance monitor/counter macros, credit controls, and power/clock controls.

Because these are masks and shifts only, the header does not specify reset values, access permissions, write-one-to-clear behavior, or ordering requirements. Those semantics must come from hardware documentation, generated default headers, or driver code.

## Dependencies and Integration

This chunk has no direct `#include` dependencies. Its practical dependencies are external and naming-based:

- Register offsets are expected from the sibling `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_offset.h`.
- The header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, alongside other SDMA instance offset/mask headers.
- Consumers likely depend on the standard AMDGPU convention that a `*_MASK` constant selects the field bits and a matching `*__SHIFT` constant is used to position or extract a field value.
- The repeated queue-family definitions imply downstream code may select one queue instance by register offset table while reusing similar field layouts. The names remain instance-specific, so consumers must choose the matching macro prefix.

## Risks and Maintenance Notes

- This appears generated. Manual edits are risky because a single bad bit position or mask can corrupt SDMA initialization, queue scheduling, VM behavior, or error handling.
- Many masks use an `L` suffix and full-width values such as `0xFFFFFFFFL` or high-bit masks such as `0x80000000L`. Consumers should use appropriately unsigned 32-bit arithmetic to avoid signed long surprises on unusual build assumptions.
- Several fields encode reserved bits or large reserved ranges. Driver code should avoid writing reserved fields unless the hardware programming sequence explicitly requires it.
- Address fields have alignment encoded by missing low bits, such as masks ending in `...FFFCL` or `...FFE0L`. Consumers must shift and mask addresses consistently; feeding raw unaligned addresses can silently drop low bits.
- Queue-family macro blocks are highly repetitive. Copy/paste or generator errors are hard to notice by inspection, especially across `GFX`, `PAGE`, and `RLC0`-`RLC5`.
- This chunk includes register-type bitmap macros that identify which SDMA registers are context/public registers. If these maps are wrong, save/restore, virtualization, debug dumping, or access filtering can diverge from the actual register layout.
- The chunk does not include compile-time assertions that masks match shifts or field widths. Validation must come from generator provenance, hardware tests, or consumers using known-good register programming paths.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but closed after line 2570.
- The requested range stops at the comment `//SDMA6_RLC5_MIDCMD_CNTL` on line 2570. The corresponding `SDMA6_RLC5_MIDCMD_CNTL__*` shift and mask macros begin immediately after this chunk.
- Queue families `RLC6` and `RLC7` are visible in the file after line 2570 but are outside this chunk.
- Whole-file completeness, including whether every SDMA6 register offset has a matching shift/mask definition, requires comparing this file with `sdma6_4_2_2_offset.h` and the remaining chunk(s).
- The actual register access semantics, reset values, and sequencing requirements are not represented in this header; they must be resolved through consumers such as `sdma_v4_0.c`, KFD Arcturus code, default-value headers, or hardware documentation.
