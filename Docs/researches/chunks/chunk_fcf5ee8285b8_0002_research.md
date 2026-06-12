# Chunk Research: chunk_fcf5ee8285b8_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h`
Line range: 2571-2956

## Scope

This chunk is the closing portion of an AMD SDMA3 ASIC register shift/mask header. It contains C preprocessor constants for SDMA3 RLC queue contexts, specifically the tail of `SDMA3_RLC5_MIDCMD_CNTL`, the full visible `SDMA3_RLC6_*` register-field set, the full visible `SDMA3_RLC7_*` register-field set, and the closing `#endif` for the header guard.

## APIs and Exports

The exported API surface is entirely macro definitions. There are no functions, types, variables, or inline helpers in this chunk. Consumer code includes this header to compose, mask, shift, or decode hardware register values for SDMA3 ring/context programming.

Visible macro families:

- `SDMA3_RLC5_MIDCMD_CNTL__*`: visible only at the end of the RLC5 mid-command control definition, covering `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.
- `SDMA3_RLC6_RB_*`: ring-buffer control, base, read/write pointer, pointer polling, read-pointer writeback address, and AQL control fields.
- `SDMA3_RLC6_IB_*`: indirect-buffer control, pointer, offset, base, size, and remaining-submission fields.
- `SDMA3_RLC6_CONTEXT_STATUS__*`: context state bits for selected, idle, expired, exception, context-switch ability/readiness, preempted, and preempt-disable state.
- `SDMA3_RLC6_DOORBELL*`, `STATUS`, `WATERMARK`, `CSA_ADDR_*`, `PREEMPT`, `DUMMY_REG`, `MINOR_PTR_UPDATE`, and `MIDCMD_DATA0` through `MIDCMD_DATA8` plus `MIDCMD_CNTL`.
- `SDMA3_RLC7_*`: a nearly identical field layout for RLC7, covering the same ring-buffer, indirect-buffer, context status, doorbell, watermark, CSA, preempt, AQL, minor pointer update, and mid-command data/control registers.

Each register field is exported as a pair of macros using the naming convention:

- `REGISTER__FIELD__SHIFT`: bit position for the field.
- `REGISTER__FIELD_MASK`: bit mask for the field value in the register.

## Control Flow

There is no runtime control flow. The preprocessor exposes constants that are later consumed by driver code. The only structural flow in this chunk is the generated register grouping:

1. Complete the RLC5 mid-command control field definitions.
2. Define RLC6 ring-buffer and indirect-buffer programming fields.
3. Define RLC6 status, doorbell, watermark, CSA, preemption, polling, AQL, minor-pointer, and mid-command fields.
4. Repeat the same register-field pattern for RLC7.
5. Close the file's include guard with `#endif`.

The repeated RLC6/RLC7 layout suggests each RLC context has the same hardware register schema with a queue/context index embedded in the macro prefix rather than in a data structure.

## State and Data Model

This chunk models hardware state as fixed bit positions and masks:

- Ring buffer enablement and sizing: `RB_ENABLE`, `RB_SIZE`, `RB_PRIV`, `RB_VMID`.
- Ring address and pointer state: `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`.
- Pointer writeback/polling state: `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `RB_RPTR_ADDR_*`, `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_*`.
- Indirect buffer state: `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, `CMD_VMID`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_*`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Context execution state: selected/idle/expired/exception/context-switch/preemption status bits.
- Doorbell state: enable/captured bits, doorbell offset, write-pointer update status, and doorbell log fields.
- Flow-control and scheduling fields: read/write watermarks, skip count, CSA address, preempt bit, AQL packet layout, minor pointer update enable, and mid-command data/control registers.

Many address masks imply alignment constraints:

- `*_ADDR_MASK` values ending in `...FCL` pair with shift `0x2`, requiring low two bits clear.
- `IB_BASE_LO__ADDR_MASK` ends in `...E0L` with shift `0x5`, requiring 32-byte alignment.
- `RB_BASE_HI__ADDR_MASK` is `0x00FFFFFFL`, exposing only the low 24 bits of the high address register.

## Dependencies and Integration Points

This chunk depends on the surrounding header for the include guard start and for earlier SDMA3 register definitions. It also depends on companion register-offset headers or tables elsewhere in the AMD DRM tree: these macros only describe field positions and masks, not MMIO addresses.

Likely consumers are AMDGPU SDMA setup, queue initialization, ring management, interrupt/status handling, doorbell programming, preemption, and context-switch paths. Those consumers will combine these masks with register offsets and MMIO access helpers from other headers/source files.

The `L` suffix on masks makes these long integer constants. Consumers should normally operate on 32-bit register values, but the exact type behavior depends on the consuming expressions.

## Risks and Invariants

- Generated-header correctness is critical: a wrong shift or mask silently corrupts hardware register programming.
- RLC6 and RLC7 definitions are highly repetitive. Manual edits risk inconsistent fields between otherwise identical context definitions.
- Address alignment masks must match hardware requirements; using raw addresses without applying the right shift/mask can drop low address bits.
- Multi-bit fields such as `RB_SIZE`, `RPTR_WRITEBACK_TIMER`, `FREQUENCY`, `IDLE_POLL_COUNT`, `CMD_VMID`, exception state, watermarks, AQL packet size, packet step, and `SPLIT_STATE` require callers to shift input values before masking or use existing helper macros from elsewhere.
- The chunk ends with `#endif`, so any chunk merge must preserve that this is the terminal section of the header.

## Unresolved Cross-Chunk References

- The beginning of `SDMA3_RLC5_MIDCMD_CNTL` and the preceding RLC5 register set are outside this chunk.
- The opening include guard and any file-level provenance comments are outside this chunk.
- Register offset/address definitions corresponding to these `*_SHIFT` and `*_MASK` macros are not visible here and must be resolved in other SDMA3 ASIC register headers.
- The actual driver call sites that use `SDMA3_RLC6_*` and `SDMA3_RLC7_*` are outside this header chunk.
- It is not visible from this chunk whether RLC0-RLC5 definitions exactly match the RLC6/RLC7 pattern or whether any earlier contexts carry hardware-specific exceptions.
