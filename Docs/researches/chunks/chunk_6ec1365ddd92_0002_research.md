# Chunk Research: chunk_6ec1365ddd92_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_2_sh_mask.h`
Line range: 2561-3002

## Scope

This chunk is the final portion of an AMDGPU SDMA0 register shift/mask header for the `sdma0_4_2_2` register block. It contains C preprocessor constants only: no functions, structs, data definitions, or executable control flow. The visible exports cover the tail of the SDMA0 RLC5 context, the full visible SDMA0 RLC6 context, the full visible SDMA0 RLC7 context, and the closing `#endif` for the include guard opened earlier in the file.

The macros follow the generated AMD register-header pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask.
- Register comments such as `//SDMA0_RLC6_RB_CNTL` group the field constants by hardware register.

The line range starts inside the RLC5 register family and therefore only sees the RLC5 fields from `CSA_ADDR_HI` onward. Neighboring context immediately before this chunk contains earlier RLC5 fields such as `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, and `CSA_ADDR_LO`.

## APIs And Macro Surface

The public API of this chunk is the set of preprocessor names available to C/C++ code that includes this hardware register header. These names are intended to be consumed with AMDGPU register helpers such as field construction, field extraction, masked writes, golden-register programming, and low-level SDMA register setup code. The chunk does not define register offsets; it defines only field shifts and masks, which must be paired with corresponding `mmSDMA0_RLC*` or `regSDMA0_RLC*` offset macros from sibling generated headers.

RLC5 tail exports include:

- Address and size fields: `SDMA0_RLC5_CSA_ADDR_HI__ADDR`, `SDMA0_RLC5_IB_SUB_REMAIN__SIZE`, `SDMA0_RLC5_RB_WPTR_POLL_ADDR_HI__ADDR`, and `SDMA0_RLC5_RB_WPTR_POLL_ADDR_LO__ADDR`.
- Control/status-like bits: `SDMA0_RLC5_PREEMPT__IB_PREEMPT`, `SDMA0_RLC5_RB_AQL_CNTL__AQL_ENABLE`, `AQL_PACKET_SIZE`, `PACKET_STEP`, and `SDMA0_RLC5_MINOR_PTR_UPDATE__ENABLE`.
- Scratch and mid-command fields: `SDMA0_RLC5_DUMMY_REG__DUMMY`, `SDMA0_RLC5_MIDCMD_DATA0` through `MIDCMD_DATA8`, and `SDMA0_RLC5_MIDCMD_CNTL` fields `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.

RLC6 exports cover the main queue/control register set:

- Ring buffer control and pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Indirect buffer control and addressing: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Runtime status/control: `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `IB_SUB_REMAIN`, `PREEMPT`, `DUMMY_REG`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`, `RB_AQL_CNTL`, and `MINOR_PTR_UPDATE`.
- Mid-command capture/control: `MIDCMD_DATA0` through `MIDCMD_DATA8` and `MIDCMD_CNTL`.

RLC7 mirrors the RLC6 API shape with the same categories and field names, replacing the `SDMA0_RLC6_` prefix with `SDMA0_RLC7_`.

Notable field shapes visible in both full RLC6 and RLC7 blocks:

- `RB_CNTL` exposes `RB_ENABLE`, `RB_SIZE`, endian/swap flags, read-pointer writeback controls, `RB_PRIV`, and `RB_VMID`.
- `RB_WPTR_POLL_CNTL` exposes `ENABLE`, `SWAP_ENABLE`, `F32_POLL_ENABLE`, `FREQUENCY`, and `IDLE_POLL_COUNT`.
- `RB_RPTR_ADDR_LO` combines `RPTR_WB_IDLE` bit 0 with a dword-aligned low address field starting at bit 2.
- `IB_CNTL` exposes `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, and `CMD_VMID`.
- `CONTEXT_STATUS` exposes scheduler/context bits: `SELECTED`, `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_ABLE`, `CTXSW_READY`, `PREEMPTED`, and `PREEMPT_DISABLE`.
- `DOORBELL` uses high-bit fields `ENABLE` at bit 28 and `CAPTURED` at bit 30.
- `WATERMARK` splits read and write outstanding thresholds into low and high fields.
- Address-low fields for doorbell, CSA, write-pointer polling, and IB base are aligned by masks that clear low bits (`0x...FFFC` or `0x...FFE0`).

## Control Flow

There is no runtime control flow in this chunk. Inclusion control is limited to the final `#endif` closing the file-level include guard. Once the header is included, every macro in this range is available to the translation unit subject to normal C preprocessor rules.

The operational control flow is external and inferred from the register semantics:

1. Driver code selects an SDMA RLC context register offset from offset headers.
2. Driver code composes or extracts field values using the `__SHIFT` and `_MASK` constants in this header.
3. MMIO/register helper code performs reads, writes, or masked updates against the selected hardware register.
4. Hardware interprets the bit layout for ring buffer setup, indirect-buffer processing, doorbells, context status, preemption, AQL packet handling, and mid-command state.

The repeated RLC6/RLC7 layout suggests these contexts are parallel hardware queues or runlist contexts with identical bit semantics but distinct register offsets. The chunk itself cannot determine when each context is enabled, scheduled, or programmed.

## State And Invariants

The state represented here is hardware register state, not software memory state. Important invariant patterns are visible:

- Every field has both a shift and a mask; consumers must apply the pair consistently.
- Full-width fields use shift `0x0` and mask `0xFFFFFFFFL`.
- Address low fields commonly start at bit 2 and mask off the low two bits, implying dword alignment. `IB_BASE_LO` starts at bit 5 with mask `0xFFFFFFE0L`, implying stronger alignment for IB base addresses.
- RLC6 and RLC7 have identical masks and shifts for corresponding fields, preserving a per-context replicated register contract.
- RLC5 tail fields use the same layout as the corresponding RLC6/RLC7 tail fields in this range.
- `IB_RPTR` and `IB_OFFSET` expose 22-bit dword-offset fields via shift `0x2` and mask `0x003FFFFCL`.
- `IB_SIZE`, `SKIP_CNTL`, and `IB_SUB_REMAIN` expose 20-bit size/count fields with mask `0x000FFFFFL`.
- `CONTEXT_STATUS__EXCEPTION_MASK` spans bits 4 through 6 (`0x00000070L`), while neighboring status bits are single-bit flags.
- `MIDCMD_CNTL__SPLIT_STATE_MASK` spans bits 4 through 7 and sits between single-bit `COPY_MODE` and `ALLOW_PREEMPT`.

Because this is a generated hardware contract, the macros are expected to match silicon documentation and the companion offset/default headers exactly. Any mismatch between shift and mask, or between this header and register offsets/defaults, can produce silent register programming errors.

## Dependencies

This chunk depends on definitions and consumers outside the visible line range:

- The file-level license, include guard name, and address block comment are defined earlier in the same header.
- Register offset macros for the same logical registers are defined in sibling AMD ASIC register headers, not here. Consumers need those offsets to address the actual MMIO registers.
- Default-value headers define reset/default values for many `mmSDMA0_RLC*` registers, separate from the field layout in this chunk.
- AMDGPU SDMA implementation code uses matching register names in version-specific drivers. Visible repository references include SDMA golden-register programming for `SDMA0_RLC5_RB_WPTR_POLL_CNTL`, `SDMA0_RLC6_RB_WPTR_POLL_CNTL`, `SDMA0_RLC7_RB_WPTR_POLL_CNTL`, and read-pointer writeback address registers.
- The macros depend on standard C preprocessor semantics and integer literal sizing. Masks use an `L` suffix, so consumers should avoid assumptions that they are plain unsigned 32-bit constants without considering usual integer conversions.
- Higher-level helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_GOLDEN_VALUE`, or direct bit operations are not defined in this chunk but are the likely consumers.

## Risks

The main risk is that this file appears generated and highly repetitive. Manual edits to one RLC context can desynchronize otherwise identical RLC5/RLC6/RLC7 layouts or desynchronize this mask header from offset/default headers generated from the same source specification.

Bitfield mistakes are high impact. An incorrect shift or mask for address, VMID, write pointer polling, doorbell, preemption, or indirect-buffer fields would not necessarily fail at compile time; it could produce malformed MMIO writes, broken queue scheduling, incorrect writeback addresses, stuck rings, lost interrupts/doorbells, or GPU hangs.

Aligned address masks require careful field construction. Consumers must shift input values according to whether they are supplying a raw byte address, a dword-aligned address field, or an already-positioned value. Address-low masks that clear low bits make this especially easy to misuse if helper conventions are misunderstood.

Signedness and width are subtle. The masks are suffixed with `L`; on common Linux targets this is fine for 32-bit register values, but code performing shifts, negation, or wider arithmetic should still use the established AMDGPU field helper macros to avoid integer-promotion surprises.

The chunk closes the include guard at line 3002. Any generated append after this line would be outside the guard and would not match the current file structure. Conversely, a missing or duplicated `#endif` would affect all consumers of the header.

## Unresolved Cross-Chunk References

- Lines before 2561 contain the beginning of the header, the include guard, base SDMA0 register masks, and most of the RLC0-RLC5 register families. This chunk starts after `SDMA0_RLC5_CSA_ADDR_LO`, so the complete RLC5 API must be reconstructed from earlier chunks.
- Offset macros such as `mmSDMA0_RLC6_RB_CNTL`, `regSDMA0_RLC6_RB_CNTL`, and base-index definitions are outside this header or outside this chunk.
- Default/reset value macros for the same registers are outside this file and must be consulted to understand reset state.
- Driver control paths that program these fields are outside this chunk; this report cannot identify every call site that writes each RLC6/RLC7 field.
- The generator or source register database for `sdma0_4_2_2_sh_mask.h` is not visible here. If field values need to change, the authoritative edit location may be outside the checked-in generated header.
