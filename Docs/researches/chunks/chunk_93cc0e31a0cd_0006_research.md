# Chunk Research: chunk_93cc0e31a0cd_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`  
Line range: 13014-13922

## Scope

This chunk is the final portion of a generated AMD SDMA 4.4.0 shift/mask header. It contains preprocessor constants for SDMA instance 4's RLC queue register fields. The chunk starts in the middle of the `SDMA4_RLC3` register group, then defines complete repeated groups for `SDMA4_RLC4`, `SDMA4_RLC5`, `SDMA4_RLC6`, and `SDMA4_RLC7`, and ends the header guard with `#endif`.

The file exports no C functions, structs, or runtime objects. Its API surface is a macro namespace: each register field has a `__SHIFT` constant and a matching `__MASK` constant intended to be combined with address macros from the paired offset header.

## API Surface

The visible public macros follow the generated pattern:

- `SDMA4_RLC<N>_<REGISTER>__<FIELD>__SHIFT`
- `SDMA4_RLC<N>_<REGISTER>__<FIELD>_MASK`

Visible RLC queues:

- `SDMA4_RLC3`: partial group only. This chunk begins at `IB_RPTR`; the preceding chunk contains `RB_CNTL`, ring base/pointer registers, write-pointer polling control, read-pointer writeback address fields, and `IB_CNTL`.
- `SDMA4_RLC4` through `SDMA4_RLC7`: complete visible groups with the same register-field layout.

Major register families in this chunk:

- Ring buffer setup and pointers for complete groups: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`.
- Ring pointer polling/writeback: `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`.
- Indirect buffer control/state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`, `PREEMPT`.
- Queue context/status: `SKIP_CNTL`, `CONTEXT_STATUS`, `STATUS`, `WATERMARK`, `MINOR_PTR_UPDATE`.
- Doorbell interface: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`.
- Context save area and scratch/debug state: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `DUMMY_REG`.
- AQL and mid-command state: `RB_AQL_CNTL`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, `MIDCMD_CNTL`.

The constants are pure compile-time data. Consumers normally include this file with `sdma_4_4_0_offset.h`; in this repository snapshot `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c` directly includes both headers.

## Control Flow

There is no executable control flow in this chunk. Compile-time control is limited to the file-level include guard that was opened near the top of the file and closed by this chunk's final `#endif`.

Operationally, the macros support driver control flow elsewhere:

- Ring setup code can set enable, size, VMID, privilege, swap, and read-pointer writeback timer fields through `RB_CNTL`.
- Pointer management can read or write low/high read/write pointer offsets and configure polling through `RB_WPTR_POLL_CNTL`.
- IB execution paths can enable indirect buffers, select command VMID, track current IB offset/base/size, and request IB preemption.
- Scheduling/preemption paths can inspect `CONTEXT_STATUS` bits such as selected, idle, expired, exception, context-switch able/ready, preempted, and preempt-disable.
- Doorbell handling can enable doorbells, detect captured doorbells, inspect logging state, and apply doorbell offset fields.
- Mid-command restore/resume paths can use `MIDCMD_DATA*` and `MIDCMD_CNTL` to expose command-split state and whether preemption is allowed.

## State

The chunk models hardware register bit state rather than C-owned state. Important state categories include:

- Ring state: enable bit, ring size field, ring VMID field, privilege bit, endian/swap controls, ring base address fields, and low/high read/write pointer fields.
- Polling/writeback state: polling enable, swap enable, F32 poll enable, polling frequency, idle poll count, writeback address fields, and read-pointer writeback idle bit.
- IB state: enable/swap/switch-inside-IB controls, command VMID, current IB read pointer, offset, base address, size, remaining sub-IB size, and one-bit IB preempt request.
- Context state: selected/idle/expired/status exception flags and context-switch/preemption readiness flags.
- Doorbell state: enable, captured flag, doorbell offset, logged backend error, and logged doorbell data.
- Resource/accounting state: skip count, read/write outstanding watermarks, AQL packet sizing, packet step, and minor pointer update enable.
- Mid-command state: eleven 32-bit data registers plus control bits for data-valid, copy-mode, split-state, and allow-preempt.

Most masks are full 32-bit or aligned subfields. Address-related low-word fields often mask off alignment bits, for example low addresses using `0xFFFFFFFCL` or IB base low using `0xFFFFFFE0L`; offset fields commonly start at bit 2. This alignment is part of the hardware ABI and must match the paired register address definitions.

## Dependencies

Direct dependencies visible from this chunk are preprocessor-only:

- The header guard `_sdma_4_4_0_SH_MASK_HEADER` is opened outside the chunk and closed here.
- The register addresses are not defined in this file; they are supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`.
- The generated names are consumed by SDMA 4.4 driver code through the include in `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`.
- The naming and field layout mirror adjacent SDMA instances and RLC queues in this same generated header. `SDMA4_RLC4` through `SDMA4_RLC7` repeat the same shape as earlier `RLC0` through `RLC3` blocks.

There are no local includes, typedefs, enum dependencies, helper macros, or C library dependencies in this line range.

## Risks

- Because this is generated hardware ABI data, any typo in a mask or shift can silently program or decode the wrong hardware bit. The most sensitive fields are address masks, VMID fields, enable bits, and preemption/status bits.
- The chunk starts midway through `SDMA4_RLC3`; a reviewer looking only at this chunk could miss that `SDMA4_RLC3` ring setup and `IB_CNTL` masks are defined immediately before line 13014.
- The repeated RLC4-RLC7 blocks invite copy/paste or generator drift risk. All four complete groups in this chunk appear structurally identical, so a single bad template field would affect multiple queues.
- Some fields are multi-bit status fields rather than booleans, especially `CONTEXT_STATUS__EXCEPTION_MASK` and `MIDCMD_CNTL__SPLIT_STATE_MASK`; treating them as one-bit flags in consumers would be incorrect.
- These macros have no type checking. Callers must apply shifts/masks consistently and pair them with the matching `regSDMA4_RLC*` offset macros from the corresponding offset header.
- The final `#endif` means this chunk owns the syntactic close of the entire header. A merge conflict or truncation at the end of this file would break all consumers of `sdma_4_4_0_sh_mask.h`.

## Unresolved Cross-Chunk References

- Earlier chunks define the file license, header guard opening, and all SDMA0-SDMA3 blocks plus the beginning of SDMA4. This chunk alone cannot establish the full file scope.
- The `SDMA4_RLC3` group is split across chunks. Lines before 13014 define `SDMA4_RLC3_RB_CNTL`, ring base/pointer, write-pointer polling, read-pointer address, and `IB_CNTL` macros; this chunk continues with `IB_RPTR` through `MIDCMD_CNTL`.
- Earlier `SDMA4_RLC0` through `SDMA4_RLC2` groups are required to verify whether all SDMA4 RLC queues have identical field layouts.
- The paired offset header is outside this chunk. It is needed to map these shift/mask field constants to concrete register addresses such as `regSDMA4_RLC<N>_*`.
- The runtime semantics of how these masks are used live outside this header, primarily in SDMA 4.4 driver code and any shared AMD register-access helper macros.
