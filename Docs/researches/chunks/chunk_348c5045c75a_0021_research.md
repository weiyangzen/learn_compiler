# Chunk Research: chunk_348c5045c75a_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 49550-52174

## Scope

This chunk is a generated AMD DCN 3.1.5 ASIC register shift/mask header slice. It contains only C preprocessor constants for hardware register fields: `__SHIFT` values and `_MASK` values. There are no functions, structs, enums, storage definitions, include directives, conditionals, or executable statements in the requested range.

The slice starts inside the `dce_dc_hpo_dp_sym32_enc2_dispdec` register family at the `DP_SYM32_ENC2_DP_SYM32_ENC_VID_STREAM_CONTROL` field definitions. It then covers HPO DP stream encoder 3, APG3, DME9, VPG9, DP Sym32 encoder 3, HPO link/DPHY encoders 0 and 1, DCHVM, HDA Azalia controller/streams, RSMU stub blocks, DC perfmon debug, VGA legacy indexed blocks, and debug indexed blocks through the first five `FMT1` debug shift macros. The range ends before `FMT1_FMT_DEBUG4`, so the `fmt1_fmtdebugind` block is incomplete here.

## APIs And Data Defined

The exported API is the macro namespace itself. Consumers include this header and combine these names with address/offset macros from companion generated headers and AMD register access helpers. The dominant pattern is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a long integer literal.

This chunk contains 2,087 `#define` lines. Major macro groups include:

- `DP_SYM32_ENC2_` tail fields for video stream enable/status, panel replay tunneling optimization, video CRC control/results/status, memory power, and spare.
- `DP_STREAM_ENC3_` fields for stream encoder clocks, pixel/audio input muxing, clock ramp FIFO reset/status/error/calibration, and spare.
- `APG3_` fields for the audio packet generator reset/enable, DP audio stream ID, debug audio generator, packet source selection, audio CRC, status/FIFO overflow, output activity, memory power, and spare.
- `DME9_` fields for metadata hubp requestor selection, metadata engine enable, stream type, double-buffer pending/taken/clear/disable state, missed-transmission status/clear, and DME memory power.
- `VPG9_` fields for generic packet indexed access/data bytes, generic SDP frame/immediate update and pending bits for packet slots 0-14, generic lock/conflict status, VPG memory power, ISRC indexed data access, and MPEG info bytes.
- `DP_SYM32_ENC3_` fields for the full Sym32 video/SDP/audio/metadata packet path: encoder enable and muxing, video FIFO/MSA/pixel format, MSA payload registers, HBLANK, generic SDP control slots 0-14, audio SDP control, metadata packet control, MSA/VBID controls, video stream enable/status, panel replay, CRC, memory power, and spare.
- `DP_LINK_ENC0_` and `DP_LINK_ENC1_` clock/spare fields.
- `DP_DPHY_SYM320_` and `DP_DPHY_SYM321_` fields for DPHY control/status, SAT update and VC rate/count/status registers, training pattern configuration and seeds/custom symbols, error status, symbol override, and CRC configuration/status/count.
- `DCHVM_` fields for HVM control, clock control, memory control, and RIOMMU control/status.
- HDA/Azalia fields for CORB/RIRB control/status/base pointers, immediate command interfaces, DMA position base, endpoint/root/input-endpoint immediate command/data/index windows, and output stream descriptors 0-7.
- RSMU DMU/DIO/HDA stub block headers with no field defines visible in this range.
- `PERFMON_DEBUG*`, VGA `SEQ*`, `CRT*`, `GRA*`, `ATTR*`, VGA/VGAIF debug, MCIF writeback debug, DPG0-3 debug, and FMT0/FMT1 debug shift macros.

## Control Flow

There is no local control flow. The declaration order is a generated hardware-register ordering:

1. Finish the DP Sym32 encoder 2 register group started in the previous chunk.
2. Define HPO DP stream encoder 3, its audio packet generator, metadata engine, video packet generator, and Sym32 encoder fields.
3. Define HPO DP link encoder and DPHY Sym32 fields for link instances 0 and 1.
4. Define DCHVM and HDA/Azalia controller, endpoint, root, input endpoint, and stream descriptor fields.
5. Define miscellaneous RSMU block markers, perfmon debug shifts, legacy VGA indexed shifts/masks, and display/writeback debug indexed shifts.
6. Enter `fmt1_fmtdebugind` and stop after `FMT1_FMT_DEBUG3`.

The implied runtime flow is outside this header. Driver code selects a register, packs field values with these shifts/masks, performs MMIO or indexed-register reads/writes, and may poll status or clear bits defined here.

## State And Data Effects

The chunk does not allocate or mutate software state. It describes hardware state layouts that other code can mutate or observe.

Important state represented by the macros includes:

- HPO DP video stream state: stream enable, deferred disable, status, MSA/VBID line-number controls, HBLANK start/end, pixel encoding, component depth, dynamic-range, Y-only, pixel encoding type, and CRC validity/results.
- Sideband packet state: VPG generic packet data bytes, frame-update/immediate-update requests and pending flags, generic lock/conflict status, ISRC data bytes, MPEG info, Sym32 generic SDP slots, audio SDP controls, and metadata packet controls.
- Audio packet state: APG enable/reset, DP audio stream ID, debug audio generation, audio CRC count/result/done/clear, FIFO overflow status/clear, HBR/audio enable status, and output activity.
- Metadata engine state: metadata source requestor, engine enable, pending/taken handshake bits, clear bits, DB disable, missed transmission status/clear, and memory power.
- DPHY/link state: link encoder clocks, DPHY enable/status, SAT stream enable/update and VC payload accounting, training-pattern generator configuration, PRBS seeds, custom symbols, lane error counters, symbol override values/force controls, and CRC capture/count controls.
- HDA state: command/response ring pointers and DMA bases, CORB/RIRB control/status/size, immediate command/status fields, output stream descriptor run/reset/interrupt/FIFO/format fields, BDL pointers, stream IDs, and LPIB aliases.
- Legacy/display debug state: VGA sequencer/CRT/graphics/attribute indexed fields, perfmon debug register selectors, MCIF writeback debug registers, DPG debug selectors, and FMT debug selectors.

Several fields have write-one-clear or clear-control semantics implied by their names, such as `*_CLR`, `*_CLEAR`, `*_DONE_CLEAR`, `*_OVERFLOW_STATUS_CLEAR`, and DPHY error clear fields. Correct handling of those side effects is in consumers, not this header.

## Dependencies

This slice depends only on the C preprocessor locally, but it is meaningful only with the surrounding generated AMD ASIC register headers:

- Companion address/offset headers define the actual register addresses or indexed register IDs for names such as `DP_SYM32_ENC3_*`, `DP_DPHY_SYM320_*`, `AZSTREAM*_OUTPUT_STREAM_DESCRIPTOR_*`, `SEQ*`, `CRT*`, and `FMT*`.
- AMDGPU/DC register helper macros elsewhere combine address, mask, and shift constants for read/modify/write and field extraction.
- HPO DP, DPHY, APG, DME, VPG, HDA/Azalia, VGA, and debug driver code supplies the legal field values, sequencing, polling, and clear semantics.
- The hardware register database or generator that emitted `dcn_3_1_5_sh_mask.h` is the real source of truth for bit positions; this chunk does not contain validation logic.

No local types or helper functions are declared in this range.

## Risks And Invariants

- Boundary context is incomplete. The chunk starts after earlier `DP_SYM32_ENC2` MSA/VBID fields and ends before the rest of `FMT1_FMT_DEBUG*`, so per-file synthesis must merge adjacent chunks for full logical blocks.
- These macros are generated hardware contracts. A wrong shift or mask may compile cleanly while programming the wrong register bits, reading incorrect status, clearing the wrong condition, or corrupting reserved bits.
- Many groups are highly repetitive across instances: DP Sym32 encoder 2/3, DPHY Sym320/Sym321, HDA streams 0-7, DPG0-3, and FMT0/FMT1. Endpoint or instance mix-ups can compile because all macros are valid but address the wrong hardware lane, stream, or block.
- Some registers expose high-bit masks such as `0x80000000L`, `0xFF000000L`, `0xF0000000L`, and full-register masks such as `0xFFFFFFFFL`. Consumers should use the established unsigned register helper types to avoid sign or width surprises.
- The header gives masks and shifts but not enumerated meanings. Callers must know valid values for pixel formats, metadata stream type, FIFO error encodings, training pattern modes, VC payload fields, HDA stream formats, VGA mode encodings, and debug index meanings.
- Fields named as status, pending, taken, reset-done, overflow, missed, or error may require polling or explicit clear sequencing. This header only identifies bit positions and does not encode those ordering rules.
- RSMU addressBlock markers in lines 51614-51639 have no visible field macros in this chunk, so a naive block parser may need to handle empty generated address blocks.

## Unresolved Cross-Chunk References

- Earlier lines contain the start of `dce_dc_hpo_dp_sym32_enc2_dispdec`, including `DP_SYM32_ENC2` control, FIFO, MSA, pixel-format, SDP, audio, metadata, MSA-control, and VBID-control fields that precede line 49550.
- Later lines contain `FMT1_FMT_DEBUG4` through the rest of the `fmt1_fmtdebugind` block and any subsequent debug blocks or file epilogue.
- Address/register offset macros corresponding to this shift/mask file are outside the requested range and likely live in sibling generated DCN 3.1.5 register headers.
- Runtime users of these fields in AMD display, HPO DP, DPHY, HDA/Azalia, VGA, and debug code are outside this chunk.
- The generator inputs or hardware spec needed to independently verify each mask/shift pair are not visible here.
