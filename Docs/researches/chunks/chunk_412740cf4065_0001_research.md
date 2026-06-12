# Chunk Research: chunk_412740cf4065_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 1-2728

## Scope

This chunk is the opening slice of the generated DCN 3.5.1 register offset header. It contains the SPDX/copyright header, the file include guard, and macro definitions for AMD display/audio register offsets and indirect register indexes. There are no functions, structs, enums, storage objects, inline helpers, or executable statements in this range.

The visible range contains 2,338 `#define` lines: one include guard, 662 `reg*` register-offset macros, 661 matching `reg*_BASE_IDX` macros, and 1,014 `ix*` indirect-index macros. The unpaired `reg` count is expected at this chunk boundary because line 2728 defines `regDCHUBBUB_DET3_CTRL` while its `_BASE_IDX` is in the following chunk.

Major covered blocks are:

- HDA/Azalia controller registers for global capabilities, CORB/RIRB, immediate command/response, DMA position, and wall-clock aliasing.
- Azalia indirect sink information, CRC result, stream latency/FIFO, endpoint, input endpoint, root codec, function group, and descriptor indexes.
- DCN351 display-decoded HDA/Azalia stream, endpoint, controller, root, and input-endpoint register pairs.
- DCCG clock/control registers and DCCG DFS registers.
- DMU power-gating, performance monitor, misc, interrupt-handler controller, FGSEC, RBBMIF, and DMCUB registers.
- MMHUBBUB MCIF writeback and MMHUBBUB global/register/performance-monitor definitions.
- The beginning of DCHUBBUB SDPIF and return-path registers, ending inside the return-path DET control sequence.

## APIs And Data Defined

This header exports C preprocessor constants. Its API is naming-convention based:

- `reg<REGISTER>` gives a register offset value.
- `reg<REGISTER>_BASE_IDX` gives the SOC15/DCN base index that consumers add to the offset.
- `ix<INDIRECT_REGISTER>` gives an indirect register index, usually selected through an index/data register pair rather than accessed as a direct MMIO offset.

The direct register offsets in this chunk use base index `3` for the top-level HDA Azalia controller block at `0x4b7000` and base index `2` for display-decoded DC/DCCG/DMU/MMHUBBUB/DCHUBBUB blocks starting around offsets `0x0000` through `0x04be`. The indirect `ix*` macros use small index values such as `0x0000`, `0x0001`, and endpoint-local ranges; they do not have `_BASE_IDX` partners because they are not direct SOC15 offsets.

The Azalia endpoint blocks are highly regular. `azf0stream0_streamind` through `azf0stream15_streamind` define five per-stream indirect indexes for FIFO size, latency counter control, worst-case latency, cumulative latency, and request count. `azf0endpoint0_endpointind` through `azf0endpoint7_endpointind` define repeated converter and pin-control indexes for audio widget capabilities, stream/channel IDs, digital converter controls, supported formats/rates, audio descriptors 0-13, sink info 0-8, hot-plug/unsolicited response controls, channel-status overrides, LPIB snapshots, coding type, and format-change status. `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind` define input converter and pin widget indexes.

The direct Azalia display-decoded blocks define index/data register pairs for streams 0-15, endpoints 0-7, and input endpoints 0-7. These are the direct MMIO registers used to access the indirect `ix*` register spaces. The controller/root/function group definitions include codec vendor/subsystem IDs, power state, reset, converter synchronization, GTC group offsets, and audio port connectivity.

The DCCG/DMU/MMHUBBUB/DCHUBBUB definitions expose display clock, power, interrupt, microcontroller, writeback, VM, SDPIF security/no-alloc, memory power, CRC, DCC statistics, compression buffer, and DET control register offsets. Bit-level fields for these registers are not defined here; they are in the matching shift/mask header.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor structure is the opening include guard:

1. License and copyright comments.
2. `#ifndef _dcn_3_5_1_OFFSET_HEADER` / `#define _dcn_3_5_1_OFFSET_HEADER`.
3. A generated sequence of address-block comments followed by macro definitions.

Runtime control flow appears in consumers. In `display/dc/resource/dcn351/dcn351_resource.c`, macros such as `SR`, `SRI_ARR`, and `DCCG_SRII` expand register-list macros into structure fields by computing `BASE(reg..._BASE_IDX) + reg...`, where `BASE_INNER(seg)` resolves through `ctx->dcn_reg_offsets[seg]`. `dmub/src/dmub_dcn351.c` uses the same pattern through `REG_OFFSET_EXP(reg_name)` when initializing DMUB register offsets. IRQ setup includes this header and uses related register macros through IRQ entry macros.

Indirect Azalia control flow is implicit: software writes one of the `ix*` values into a corresponding direct `*_INDEX` register and then reads or writes the paired `*_DATA` register. This chunk defines both sides for many Azalia stream/endpoint/input-endpoint spaces, but it does not implement the read/write sequence.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read or write hardware, mutate driver state, take locks, perform polling, or define volatile objects.

The constants indirectly control hardware state when included by DCN351 display code. Wrong values here would cause consumer register tables to point at the wrong MMIO address or indirect register index. Affected state surfaces include:

- HDA/Azalia command rings, interrupt/status registers, stream index/data windows, endpoint index/data windows, codec function group controls, hot-plug response, audio descriptors, sink info, and input endpoint controls.
- DCCG display clock and DTO controls, clock-gating controls, and DFS-related state.
- DMU/DMCUB power-gating, interrupt, scratch, mailbox, GPINT, and performance-monitor state.
- MMHUBBUB writeback and memory hub state.
- DCHUBBUB VM/AGP/HBM aperture, SDPIF security/no-allocation attributes, request-rate limiting, memory power state, return-path CRC/DCC statistics, compression buffer, and DET controls.

Several macros intentionally alias the same offset because different fields share one physical register. Examples visible near the beginning include `regGLOBAL_CAPABILITIES`, `regMINOR_VERSION`, and `regMAJOR_VERSION` sharing `0x4b7000`, and `regWAKE_ENABLE` and `regSTATE_CHANGE_STATUS` sharing `0x4b7003`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h` supplies field shifts and masks for the offsets in this file. Offset macros alone are insufficient for safe bit programming.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` includes this header to populate DCCG, audio, hubbub, MMHUBBUB, DMU, power-gating, VMID, DIO, and other DCN351 resource register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c` includes this header to initialize DMUB DCN35 register offsets through `REG_OFFSET_EXP`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c` includes this header for IRQ register table construction alongside the matching shift/mask header.
- Register-list macros from hardware object headers such as audio, DCCG, hubbub, MMHUBBUB, DMU, and DMUB headers depend on exact macro names from this generated offset header.
- `ctx->dcn_reg_offsets[]` and the broader SOC15/IP base infrastructure provide the base address selected by each `_BASE_IDX`; this file supplies only offset and base-index constants.
- The source of truth is the ASIC register database or hardware specification used to generate this header. The local header structure suggests generated metadata, but local code cannot independently verify silicon correctness.

## Risks And Invariants

- Pairing invariant: every direct `reg*` offset should have a matching `reg*_BASE_IDX`. This chunk has one boundary exception: `regDCHUBBUB_DET3_CTRL` appears without its base-index partner because the range ends immediately after the offset macro.
- Prefix semantics matter. `reg*` macros are direct register offsets; `ix*` macros are indirect indexes. Treating an `ix*` value as a direct MMIO offset would target the wrong address space.
- `_BASE_IDX` values are as important as offset values. An otherwise correct register offset with the wrong base index would be added to the wrong DCN/SOC15 base.
- The repeated Azalia endpoint, stream, and input-endpoint blocks differ mostly by instance number. Generation or manual-edit errors could silently wire one endpoint/stream instance to another.
- Many direct registers are index/data windows into indirect spaces. Consumers must preserve correct ordering and serialization around writes to `*_INDEX` followed by `*_DATA`; this header does not encode locking or sequencing.
- Shared-address aliases are expected for packed registers with multiple named fields. Audits should not treat all duplicate offsets as errors, but duplicates must remain synchronized with the matching field masks.
- The header is global preprocessor namespace. Including incompatible ASIC-family offset headers in one translation unit could create duplicate macro names or select the wrong register layout.
- The DCHUBBUB VM, AGP, HBM, security-level, no-alloc, and memory-power offsets affect memory request routing and power state; wrong constants here can cause display hangs, page/address translation failures, or writes to unrelated display registers.
- The chunk starts at the file include guard but does not contain the closing `#endif`, so syntax validation must consider later chunks.

## Unresolved Cross-Chunk References

- The closing `#endif` for `_dcn_3_5_1_OFFSET_HEADER` is outside this chunk.
- `regDCHUBBUB_DET3_CTRL_BASE_IDX` and the rest of the `dce_dc_dchubbubl_hubbub_ret_path_dispdec` register block follow line 2728.
- Later chunks likely contain the remaining DCHUBBUB return-path controls and the bulk of DCN display pipeline register offsets, including HUBP, DPP, OPP, OTG, MPC, DSC, DIO, AUX, and related blocks referenced by DCN351 resource and IRQ code.
- Bit-level meanings, reserved fields, write-one-to-clear semantics, and polling requirements require `dcn_3_5_1_sh_mask.h` and consumer code outside this chunk.
- The actual hardware programming sequences for Azalia indirect access, DCCG clock setup, DMU/DMCUB operations, MMHUBBUB writeback, and DCHUBBUB VM/power programming are not present in this offset-only slice.
