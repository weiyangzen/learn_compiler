# Chunk Research: chunk_e80d77588eca_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 5105-7506

## Scope

This chunk is a middle slice of the generated GC 11.0.3 shift/mask header. It defines C preprocessor constants for register bitfields, using the conventional `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro API consumed by AMDGPU register helpers.

The range is data-only header content. It contains no functions, structs, enums, executable statements, or include-guard boundaries. The visible span starts at `SDMA1_QUEUE7_DOORBELL`, after the preceding chunk has already defined the beginning of `SDMA1_QUEUE7_CONTEXT_STATUS`, and it ends inside the `IA_UTCL1_STATUS_2` field list before that register's final shift and mask macros.

Visible address blocks are:

- Tail of SDMA1 queue 7 context/register state before a new address-block marker.
- `gc_sdma0_sdma0hypdec` and `gc_sdma0_sdma1hypdec`: SDMA0/SDMA1 hypervisor decode fields.
- `gc_sdma0_sdma0perfsdec` and `gc_sdma0_sdma1perfsdec`: SDMA performance counter setup fields.
- `gc_sdma0_sdma0perfddec` and `gc_sdma0_sdma1perfddec`: SDMA performance counter data/result fields.
- `gc_grbmdec`: GRBM status, reset, trap, read/write error, fence, scratch, and virtualization fields.
- `gc_cpdec`: command processor status, busy/stall, queue, threshold, interrupt debug, and private-violation fields.
- Start of `gc_padec`: VGT FIFO/latency fields and the beginning of `IA_UTCL1_STATUS_2`.

The chunk contains 2,178 visible `#define` lines across 197 register names: 1,094 `__SHIFT` macros and 1,084 `_MASK` macros. The mismatch is expected for this line range because the chunk ends before the `IA_UTCL1_STATUS_2` mask definitions.

## APIs And Data Defined

The public API surface is the macro namespace for field extraction and construction. Consumers use these constants with AMDGPU helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, register-table update helpers, or direct mask/shift expressions after reading or before writing GC registers from the matching offset header.

Major macro families in this chunk include:

- SDMA1 queue 7 fields: doorbell enable/capture/log/offset fields, CSA address halves, scheduling IDs and context quantum, indirect-buffer remaining/preempt fields, write-pointer polling address fields, AQL controls, minor pointer update, ring-buffer preempt request, and mid-command data/control fields.
- SDMA0 and SDMA1 hypervisor decode fields: ucode address/data and broadcast ucode registers, VM context base/control, active VF/PF function identification, virtual reset request bits, context/public register-type bitmaps, VM control, and F32 control fields.
- SDMA performance setup and data fields: per-counter config fields for event select, instance select, unit mask, start/count/clear controls, result counter selection, misc controls, counter select registers, and 32-bit low/high result halves.
- GRBM fields: global control/skew, status and per-shader-engine status bits, soft-reset bits for major GC clients, graphics clock enables, read/write error decode fields, interrupt control, trap address/data/masks, DSM bypass, chip revision, RSMU config/read-error fields, IH credit, power-control fields, UTCL2 invalidation ranges, invalid pipe, fence ranges, scratch registers, and async VF violation programming.
- CP fields: CPC/CPF debug controls; CPC/CPF/CP status, busy, stalled, and free-count registers; MEC/ME/PFP header and instruction-pointer dumps; scratch index/data; halted/stalled state counters; ring-buffer read pointers; write-pointer poll controls; ROQ/STQ/MEQ threshold, availability, and pointer status fields; command index/data fields; CP interrupt debug status; and private violation address fields.
- PA/VGT start fields: VGT DMA/draw FIFO depth fields, VGT memory-controller timestamp resolution, and the first IA UTCL1 status fields.

This header does not define register offsets. The paired offset API for these same registers lives in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`, for example `regSDMA1_QUEUE7_DOORBELL`, `regGRBM_STATUS2`, `regCP_INT_STAT_DEBUG`, and `regIA_UTCL1_STATUS_2`.

## Control Flow

There is no runtime control flow in this chunk. All content is preprocessor data used at compile time.

The consuming control pattern is indirect:

1. A GC 11.0.3 implementation file includes `gc_11_0_3_offset.h` and `gc_11_0_3_sh_mask.h`.
2. Code reads or writes a register via a generated offset such as `regGRBM_STATUS2`.
3. Helper macros combine the raw register value with a field's shift and mask macro, for example to test whether a block is busy, decode a violation source, set a soft-reset bit, program a counter selector, or update a queue-control field.
4. Driver logic branches on the extracted value or writes the constructed value back to MMIO.

The header therefore affects control flow only through its consumers. A wrong shift or mask can make later driver code take the wrong idle/reset/error path even though this file has no branches.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state layout.

State interpreted or programmed by consumers includes:

- SDMA queue doorbells, polling addresses, AQL mode, preemption, scheduling, CSA address, and mid-command save/restore state.
- SDMA microcode, virtualization, VM context, public/context register save masks, F32, and performance-counter state for both SDMA engines.
- GRBM global graphics busy/idle state, per-SE busy state, soft reset selection, clock enable state, trap and fault capture, read/write error metadata, RSMU/IH/fence/scratch state, and VF violation programming.
- CP pipeline state across CPC, CPF, MEC, ME, and PFP, including busy/stall diagnostics, command queues, ring buffers, ROQ/STQ/MEQ watermarks and pointers, interrupt debug bits, and private violation capture.
- PA/VGT/IA status at the end of the chunk, including FIFO depths, timestamp resolution, and partial IA UTCL1 busy/fault/retry/PRT status layout.

Because these are generated hardware bitfield definitions, the core data invariant is exact agreement with the ASIC register specification. The field names, numeric shifts, masks, and suffix conventions are all part of the compile-time API.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c` includes both `gc_11_0_3_offset.h` and this `gc_11_0_3_sh_mask.h` for GC 11.0.3 register access.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c` also includes this header and uses the matching offset header while programming IMU/RLC golden values.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`, provides the `reg*` register addresses that pair with this chunk's field macros.
- Generic AMDGPU register helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, and `SOC15_REG_OFFSET` rely on the exact macro names produced here.
- Neighbor GC generated headers for other ASIC revisions are similar but not authoritative for GC 11.0.3. Cross-version field names can match while individual shifts, masks, or available fields differ.

## Risks And Invariants

- Shift/mask pairs must remain synchronized. A mask that does not correspond to its shift can silently corrupt field extraction or writes.
- Token-pasting helpers depend on exact names. Renaming `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` breaks consumers even if the numeric value is unchanged.
- This chunk is not standalone. Local validation must account for the chunk starting after `SDMA1_QUEUE7_CONTEXT_STATUS` and ending before `IA_UTCL1_STATUS_2` is complete.
- Full-width masks such as `0xFFFFFFFFL` and aligned address masks such as `0xFFFFFFFCL` are intentional. Simplifying or normalizing them can remove address-alignment semantics used by readers.
- Bitmap registers such as `SDMA*_CONTEXT_REG_TYPE*`, `SDMA*_PUB_REG_TYPE*`, `GRBM_SOFT_RESET`, and many CP busy/stall registers encode many independent boolean fields in one register; a one-bit shift error changes the meaning of a different hardware block.
- Reserved fields are still part of the hardware layout. Removing reserved macros or reusing their bit ranges for adjacent fields can change generated API compatibility and diagnostic behavior.
- Repeated SDMA0/SDMA1 blocks are deliberately parallel. Copy/paste repair must preserve the engine prefix; mixing SDMA0 and SDMA1 names would compile in some contexts but address or decode the wrong engine state.
- Diagnostic/status fields are often read during reset, fault, RAS, hang, or idle paths. Incorrect masks may hide a real busy or error condition and lead to unsafe reset sequencing or misleading logs.

## Unresolved Cross-Chunk References

- Lines before 5105 contain the earlier `SDMA1_QUEUE7_CONTEXT_STATUS` definitions and the start of the larger SDMA queue-register sequence. This chunk begins immediately after that register's mask list.
- Lines after 7506 complete `IA_UTCL1_STATUS_2` with `PRT_UTCL1ID` and all visible mask definitions, then continue through the rest of `gc_padec` and later GC blocks.
- The include guard, license, initial SDMA0/SDMA1 decode blocks, and final `#endif` are outside this requested range.
- Register offsets and base-index data are outside this chunk in `gc_11_0_3_offset.h`; absolute MMIO addresses cannot be derived from this chunk alone.
- Executable consumers that interpret these fields are outside this generated header, primarily AMDGPU GC, SDMA, IMU/RLC, reset, interrupt, and diagnostic paths.
- The hardware register database or generator that produced the header is not present in this chunk, so reasons for gaps, reserved bit ranges, and block ordering remain external.
