# Chunk Research: chunk_82b8c534b32f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`
Line range: 1-2771

## Scope

This chunk is the opening portion of the generated AMD DCN 1.0 register-offset header. It contains the copyright/license block, include guard start, address-block comments, and a large set of `#define` macros mapping symbolic register names to numeric offsets plus companion `_BASE_IDX` macros.

The range covers early DCN display, audio, clock, hub, writeback, and hub pipe register families. It ends inside the `dce_dc_dcbubp1_dispdec_hubpreq_dispdec` block after `mmHUBPREQ1_DST_AFTER_SCALER_BASE_IDX`, so the `HUBPREQ1` register family and the file-level include guard continue in later chunks.

## APIs And Data Defined

- The public surface is macro-only: `mm...` register offset constants and matching `mm..._BASE_IDX` constants for use by AMDGPU/DCN register access macros.
- Lines 21-22 open the `_dcn_1_0_OFFSET_HEADER` include guard.
- This chunk contains 2,333 `#define` lines: 1,167 register-name offset macros and 1,166 `_BASE_IDX` macros.
- Address-block comments group the defines by hardware block and instance. Visible groups include HDA/Azalia controller and stream blocks, VGA legacy blocks, DCCG clock blocks, DC perfmon blocks, DMU/DMCU/IHC blocks, writeback converter/scaler blocks, MCIF writeback blocks, MMHUBBUB, DCHUBBUB, and DCBUBP/HUBP/HUBPREQ cursor-related blocks.
- Offset macros use a consistent `mm<REGISTER>` naming convention. Instance suffixes such as `AZSTREAM0..7`, `CNV0..1`, `WBSCL0..1`, `MCIF_WB0..1`, `HUBP0..1`, and `HUBPREQ0..1` expose replicated hardware units.
- `_BASE_IDX` values visible in this chunk are `0`, `1`, or `2`. These are part of the register-addressing contract used by AMD display register helpers to select the correct base-address table entry for a given offset.
- Some names intentionally alias the same numeric offset, reflecting hardware register windows or read/write/index/data views. Examples include legacy VGA aliases at offsets `0x002d`-`0x0033`, HDA CORB/RIRB fields sharing offsets, stream `FIFO_SIZE` and `FORMAT` sharing stream offsets, and Azalia endpoint index/data register pairs.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control is the include guard start. All other content is unconditional macro definition or comment text.

Runtime control flow is indirect: driver code that includes this header passes these macros to register read/write/update helpers. Those call sites decide sequencing, locking, polling, error handling, and whether a register is read-only, write-only, latched, indexed, or stateful. None of that behavior is encoded in this offset header.

## State And Data Effects

- The header itself stores no data and mutates no state.
- The macros name hardware state that consuming driver code may read or write. Visible state domains include audio DMA descriptors, VGA compatibility registers, display clock generation and DTO programming, power-gating domains, DMCU firmware/control registers, interrupt/status registers, writeback buffer and scaler setup, memory controller interface writeback buffers, DCHUBBUB arbitration and watermark controls, VM aperture/page-table controls, surface flip state, cursor state, and performance counters.
- Correct state access depends on pairing each offset macro with its `_BASE_IDX` macro and with the corresponding mask/shift/field headers. A raw offset alone is not enough to perform a safe register operation.
- Several families expose low/high address halves or luma/chroma/primary/secondary variants. Consuming code must program these as coherent register sets; this chunk only supplies the addresses.

## Dependencies

- This header is part of the Linux AMDGPU DCN ASIC register include set under `drivers/gpu/drm/amd/include/asic_reg/dcn`.
- Consumers are expected to include matching DCN 1.0 mask/shift headers, such as `dcn_1_0_sh_mask.h`, and AMD display register helper macros that combine `mm...`, `mm..._BASE_IDX`, and field masks.
- The numerical meaning of `_BASE_IDX` depends on base-address tables or register access infrastructure outside this chunk.
- Hardware semantics for each register are not documented here; they come from AMD DCN register specifications and from the driver modules that use these macros.

## Risks And Invariants

- This appears generated. Manual edits are high risk because register names, offsets, instance numbering, and `_BASE_IDX` values must match the ASIC register database exactly.
- The one-to-one pattern between most offset macros and `_BASE_IDX` macros is an invariant expected by register-list macros and generated driver tables. Missing or mismatched companion macros can break compilation or route accesses to the wrong MMIO aperture.
- Intentional aliases must be preserved. Deduplicating same-offset macros would remove semantic names used by callers for different hardware views.
- Block instance spacing is meaningful. Repeated families such as Azalia streams, writeback instances, MCIF writeback instances, and HUBP/HUBPREQ instances rely on consistent per-instance offsets.
- The chunk boundary is not a semantic boundary. It cuts off the `HUBPREQ1` block before later registers such as prefetch, vblank, nominal, delivery, cursor, and memory-power controls that are visible in the complete `HUBPREQ0` block earlier in this chunk.
- The header guard is opened but not closed in this range; any parser treating this chunk alone as a complete C header will see an unterminated preprocessor region.

## Unresolved Cross-Chunk References

- The remainder of `dcn_1_0_offset.h` continues after line 2771, including the rest of `HUBPREQ1` and many later DCN register blocks.
- Matching mask/shift definitions and field-level semantics are outside this chunk.
- Register access helper macros and the base-index-to-address mapping are outside this chunk.
- Call sites that order reads/writes, handle hardware synchronization, poll status bits, or protect MMIO access are outside this chunk.
- The generation source for these offsets is not visible here, so the authoritative source for validating offset values is unresolved within this chunk.
