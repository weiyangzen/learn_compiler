# Chunk Research: chunk_e04956761f8f_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h`  
Line range: 2571-2956

## Scope

This chunk is the tail of a generated-style AMD SDMA1 register shift/mask header. It starts inside the `SDMA1_RLC5_MIDCMD_CNTL` register definition, then fully covers the `SDMA1_RLC6_*` and `SDMA1_RLC7_*` register-field macros, and ends with the file-level `#endif`.

There are no functions, structs, enums, includes, or executable statements in this range. The API surface is entirely C preprocessor macros that describe bit shifts and bit masks for hardware register fields.

## APIs and Exports

The chunk exports 300 `#define` constants. Each logical field is represented by one or both of:

- `SDMA1_<block>_<register>__<field>__SHIFT`: bit offset for the field.
- `SDMA1_<block>_<register>__<field>_MASK`: bit mask for the field.

Visible macro groups:

- `SDMA1_RLC5_MIDCMD_CNTL`: only the trailing mid-command control fields are present in this chunk: `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.
- `SDMA1_RLC6_*`: complete visible RLC6 register-field block for ring buffer control, base pointers, read/write pointers, write-pointer polling, indirect buffer control, context status, doorbell, watermarks, CSA address, preemption, AQL control, minor pointer update, and mid-command data/control registers.
- `SDMA1_RLC7_*`: the same visible register-field pattern as RLC6, with equivalent field layouts under the RLC7 prefix.

Important RLC6/RLC7 register families in this chunk:

- Ring buffer setup: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`.
- Write pointer polling and writeback: `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`.
- Indirect buffer registers: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`.
- Scheduling/context state: `SKIP_CNTL`, `CONTEXT_STATUS`, `PREEMPT`, `MINOR_PTR_UPDATE`.
- Doorbell/status/diagnostic registers: `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `DUMMY_REG`.
- Resource and queue behavior: `WATERMARK`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `RB_AQL_CNTL`.
- Mid-command save/restore or split-copy state: `MIDCMD_DATA0` through `MIDCMD_DATA8`, plus `MIDCMD_CNTL`.

## Control Flow

There is no runtime control flow. The only control-flow-like construct in the chunk is the closing `#endif` at line 2956, which terminates a conditional opened before this chunk, probably the header guard or generated include guard for this register header.

Consumers create behavior by combining these macros with register read/write helpers elsewhere, typically by shifting values by the `__SHIFT` constant and masking with the corresponding `_MASK` constant. This chunk itself performs no validation, sequencing, register access, or branching.

## State Model

The macros describe hardware-visible state for SDMA1 RLC queues 6 and 7, plus the tail of queue 5 mid-command state.

State represented by RLC6/RLC7 macros includes:

- Queue enablement and attributes: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RB_PRIV`, and `RB_VMID`.
- Ring pointer state: low/high read and write pointer offsets, read-pointer writeback address, and write-pointer polling address.
- Writeback/polling behavior: `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `F32_POLL_ENABLE`, `FREQUENCY`, and `IDLE_POLL_COUNT`.
- Indirect buffer state: enablement, swap mode, base address, size, current read pointer, command VMID, and sub-remaining size.
- Context/scheduler status: selected, idle, expired, exception, context-switch able/ready, preempted, and preempt-disable bits.
- Doorbell state: enable/captured bits, offset, logged backend error, and logged data.
- Flow-control and performance knobs: read/write outstanding watermarks and AQL packet sizing/step controls.
- Preemption and mid-command state: `IB_PREEMPT`, `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, `ALLOW_PREEMPT`, and nine 32-bit mid-command data registers.

The constants encode alignment constraints implicitly. Examples visible in this range include address fields starting at bit 2 (`*_ADDR_LO`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, `RB_WPTR_POLL_ADDR_LO`), indirect-buffer base low starting at bit 5, and offsets using masks such as `0x003FFFFCL`.

## Dependencies and Integration

This header chunk depends only on the C preprocessor and on external code knowing the register addresses and access helpers. Address definitions for the same registers are expected to live in sibling generated headers, commonly an `*_offset.h` file or another section of this ASIC register include tree.

The macros are meant to be consumed by AMDGPU SDMA code or generated register access utilities. Integration usually requires:

- A register address macro for the same register name.
- A helper or inline operation that applies mask/shift pairs consistently.
- Hardware sequencing rules from SDMA queue setup code, because this header only exposes field layout.

RLC6 and RLC7 are structurally mirrored in this chunk. Code that handles multiple RLC queues may rely on that naming regularity, but the C preprocessor does not provide type safety or compile-time association between a register address and its mask macros.

## Risks

- Bitfield drift: these constants must exactly match the SDMA1 4.2.2 hardware specification. A wrong shift or mask can silently program the wrong register bits.
- Copy/paste symmetry risk: RLC6 and RLC7 definitions are nearly identical. This is expected for replicated queues, but it also makes accidental prefix or value mismatches hard to spot in review.
- Partial chunk boundary: the `SDMA1_RLC5_MIDCMD_CNTL` block begins before line 2571. Any whole-register analysis for RLC5 needs the previous chunk.
- Address/mask coupling risk: consumers must pair these masks with matching register address macros from elsewhere. The header itself cannot prevent using an RLC6 mask with an RLC7 address or vice versa.
- Literal width/sign risk: masks use `L` suffixes. On normal Linux C targets this is acceptable, but downstream tooling that assumes fixed 32-bit unsigned constants should normalize the values explicitly.
- Alignment risk: low-address fields mask off low bits. Callers that pass byte addresses without applying the expected alignment and shift may lose address bits.
- Header closure risk: because the range ends with `#endif`, edits that add content after line 2956 would place it outside the include guard unless the earlier conditional structure is changed.

## Unresolved Cross-Chunk References

- The start of `SDMA1_RLC5_MIDCMD_CNTL` is outside this chunk. Lines 2571-2578 expose only its field shifts and masks; the preceding comment and any earlier RLC5 register blocks must be resolved from the previous chunk.
- The opening conditional matched by the final `#endif` is outside this chunk. The guard name and any file prologue/license/generator metadata must be resolved from earlier lines.
- Register address definitions are not present in this chunk. Any consumer analysis needs the companion address/header definitions for `SDMA1_RLC6_*` and `SDMA1_RLC7_*`.
- Runtime usage is not visible here. The actual ordering rules for enabling rings, configuring doorbells, setting VMIDs, programming IBs, and triggering preemption must be resolved in AMDGPU SDMA implementation files that include this header.
