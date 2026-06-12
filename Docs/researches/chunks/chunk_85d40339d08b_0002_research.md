# Chunk Research: chunk_85d40339d08b_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_sh_mask.h`  
Line range: 2571-2956

## Scope

This chunk covers the tail of the SDMA6 RLC5 mid-command control field definitions, the complete SDMA6 RLC6 and RLC7 register shift/mask definitions in this header, and the closing `#endif` for the header guard. The file is a generated-style AMD ASIC register bitfield header: it contains no functions, structs, runtime code, or executable control flow. Its purpose is to expose named bit positions and masks for SDMA ring, indirect-buffer, doorbell, context-status, AQL, pointer-polling, preemption, context-save, and mid-command registers.

## APIs And Outputs

The API surface is a set of C preprocessor macros. Each register block defines `__SHIFT` constants for bit positions and `__MASK` constants for the corresponding bitfields.

- Lines 2571-2578 finish `SDMA6_RLC5_MIDCMD_CNTL`, defining `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.
- Lines 2579-2766 define the RLC6 channel's bitfields, including `SDMA6_RLC6_RB_CNTL`, ring base/read/write pointer fields, write-pointer polling fields, read-pointer writeback address fields, `IB_CNTL`, IB pointer/base/size fields, skip count, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, CSA address fields, IB remaining size, preempt control, dummy register, AQL control, minor pointer update, `MIDCMD_DATA0` through `MIDCMD_DATA8`, and `MIDCMD_CNTL`.
- Lines 2767-2954 define the same field set for RLC7, with the same bit layout and macro naming pattern under the `SDMA6_RLC7_` prefix.
- Line 2956 closes the include guard for the whole header.

The companion register address API is outside this chunk in `sdma6_4_2_2_offset.h`; searches under `sources/linux/drivers/gpu/drm/amd` show these masks paired primarily with companion `mmSDMA6_RLC6_*` and `mmSDMA6_RLC7_*` offset definitions rather than direct driver references in this subset.

## Control Flow

There is no runtime control flow. Compile-time inclusion is the only flow:

1. A C source or another header includes this register mask header.
2. The preprocessor makes the selected `SDMA6_RLC[5-7]_*__SHIFT` and `SDMA6_RLC[5-7]_*__MASK` macros available.
3. Driver code can compose register values by shifting field values by `__SHIFT` and masking with `__MASK`, usually together with the matching `mmSDMA6_RLC*` register offsets from the offset header.
4. The closing `#endif` ends the header guard, so any following chunks are outside this file.

The visible field grouping implies hardware programming flows for SDMA ring setup, write-pointer polling, indirect-buffer execution, context switching/preemption, doorbell signaling, AQL packet handling, and mid-command state capture, but this chunk only supplies numeric constants for those flows.

## State

No mutable state is declared or modified. The chunk represents hardware state layout through constants:

- Ring-buffer state: `RB_ENABLE`, `RB_SIZE`, byte-swap flags, read-pointer writeback enable/swap/timer, privilege, VMID, base address, read/write pointers, and polling address/control fields.
- Indirect-buffer state: IB enable/swap, switching behavior, command VMID, IB read pointer, offset, base, size, sub-remaining size, and skip count.
- Context/preemption state: selected/idle/expired/exception/context-switch/preempt status bits, `PREEMPT__IB_PREEMPT`, CSA address fields, and `PREEMPT_DISABLE`.
- Doorbell and status state: doorbell enable/captured bits, update-failure count, update-pending bit, doorbell log BE error/data, and doorbell offset.
- Flow-control and diagnostics state: read/write outstanding watermarks, dummy register field, AQL enable/packet sizing/step fields, minor pointer-update enable, and mid-command data/control fields.

RLC6 and RLC7 use identical bit positions and masks throughout this chunk, indicating duplicated per-queue register layouts at different register offsets.

## Dependencies

This header depends on the C preprocessor and on the header guard opened earlier in the file. It does not include other files in this chunk.

Functional use depends on external register address definitions, especially the matching `mmSDMA6_RLC6_*` and `mmSDMA6_RLC7_*` macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_offset.h`. Consumers are also expected to use common AMDGPU register access helpers and bitfield idioms defined elsewhere, such as read/modify/write helpers or field-preparation macros. The hardware semantics of each field are defined by the SDMA6 ASIC specification, not by this header.

The opening RLC5 lines depend on the start of `SDMA6_RLC5_MIDCMD_CNTL` being in the previous chunk. The closing `#endif` depends on the include guard condition at the top of the file, also outside this range.

## Risks

- These values are hardware ABI constants. Any incorrect bit shift or mask can program the wrong register bits and affect SDMA queue enablement, VMID selection, pointer writeback, polling cadence, IB execution, doorbell handling, preemption, or context-switch reporting.
- Address fields have alignment encoded in masks and shifts: several low-address fields start at bit 2, IB base low starts at bit 5, and high-address masks vary between full 32-bit and 24-bit. Consumers must preserve those alignment requirements.
- Several status fields are multi-bit or packed. `CONTEXT_STATUS__EXCEPTION_MASK` spans bits 4-6, `RB_SIZE_MASK` spans bits 1-5, `RPTR_WRITEBACK_TIMER_MASK` spans bits 16-20, and AQL packet size/step fields span multiple bits; treating them as booleans would lose information.
- Doorbell enable/captured bits live high in the word at bits 28 and 30. Hardcoded literals or signed integer misuse in consumers could cause subtle bugs; these macros use `L` suffixed constants but still depend on normal C integer promotion behavior.
- The line range ends with the file's `#endif`; any generator or merger that assumes more definitions follow this chunk would be wrong.
- Because RLC6 and RLC7 layouts are duplicated, mechanical edits risk changing only one channel and creating inconsistent per-queue programming.

## Unresolved Cross-Chunk References

- The start of the `SDMA6_RLC5_MIDCMD_CNTL` block is before line 2571; this chunk only contains its final eight definitions.
- The header guard, license/header comments, and earlier SDMA6/RLC register blocks are outside this range.
- Register offsets for all RLC6 and RLC7 registers are outside this file chunk in `sdma6_4_2_2_offset.h`.
- Actual consumers that write/read these registers are outside this generated mask header; this chunk does not show whether RLC6/RLC7 are enabled by a given ASIC path, how queue indices map to driver instances, or which fields are read-only versus writable.
- Hardware reset defaults, legal field values, timing constraints, and side effects are not encoded here and must be resolved from the ASIC documentation or adjacent driver code.
