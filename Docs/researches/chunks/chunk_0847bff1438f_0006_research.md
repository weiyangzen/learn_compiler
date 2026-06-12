# Chunk Research: chunk_0847bff1438f_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`, lines 12822-15089.

## Scope

This chunk is the final generated-style register offset section of the DCN 3.1.2 offset header. It contains only preprocessor constants and address-block comments; there are no functions, structs, enums, local variables, executable statements, or include directives in this range.

The range starts in the middle of the `dce_dc_dsc2_dispdec_dscc_dispdec` block: lines 12822-12828 finish the `regDSCC2_*` Display Stream Compression compressor offsets that began before this chunk. The range ends with `#endif` on line 15089, closing a header guard opened earlier in the file.

Within the requested range there are 1,950 `#define` lines: 1,509 register/index offset symbols plus 441 paired `_BASE_IDX` symbols for memory-mapped `reg*` entries.

## APIs And Macro Surface

The public surface is a set of C preprocessor register-address constants using two conventions:

- `reg...` macros define MMIO register offsets, usually followed by a matching `reg..._BASE_IDX` macro that selects the register base array/index used by AMD display register access helpers.
- `ix...` macros define indirect register indices. These appear for VGA and Azalia/HDA-style indexed blocks and do not have `_BASE_IDX` companions in this chunk.

Major macro groups visible in this chunk:

- DSC2 tail and DSC interface/top/perfmon blocks: `regDSCC2_*`, `regDSCCIF2_*`, `regDSC_TOP2_*`, and `regDC_PERFMON21_*` cover remaining DSC compressor rate-buffer/debug offsets, DSC interface config, top-level DSC control/debug, and DSC perf counters.
- HPO top, stream mapper, and perfmon blocks: `regHPO_TOP_*`, `regDP_STREAM_MAPPER_CONTROL0..3`, and `regDC_PERFMON22_*` define top-level high-performance output control and counters.
- HPO HDMI stream encoder 0 side blocks: `regAFMT5_*`, `regDME5_*`, and `regVPG5_*` cover audio formatter, data-mapper memory/control, and generic video packet generator registers.
- HPO DP stream encoders 0-3: repeated `regDP_STREAM_ENC{0..3}_*`, `regAPG{0..3}_*`, `regDME{6..9}_*`, `regVPG{6..9}_*`, and `regDP_SYM32_ENC{0..3}_*` blocks expose stream-clock/input/audio controls, audio packet generators, DME blocks, VPG packet controls, 32-symbol encoder video MSA/pixel-format/SDP/audio/metadata/CRC/debug registers.
- HPO DP link/PHY blocks: `regDP_LINK_ENC0_*`, `regDP_LINK_ENC1_*`, `regDP_DPHY_SYM320_*`, and `regDP_DPHY_SYM321_*` cover link encoder control and DP PHY 32-symbol training-pattern, DPCD, debug, FIFO, control-character, MST, SDP, and clock-ramp/FEC-related offsets.
- DCHVM and legacy VGA indexed blocks: `regDCHVM_*`, `ixSEQ*`, `ixCRT*`, `ixGRA*`, and `ixATTR*` define display HVM control/status and VGA sequencer/CRT/graphics/attribute register indices.
- Azalia endpoint/controller/root indirect blocks: `ixAZALIA_F0_CODEC_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZ_F0_CODEC_*`, and CRC result index blocks define HDA codec, audio descriptor, sink information, and CRC result indices.
- Azalia stream and endpoint replicas: `ixAZF0STREAM0..15_*`, `ixAZF0ENDPOINT0..7_*`, and `ixAZF0INPUTENDPOINT0..7_*` repeat stream descriptor, output endpoint, and input endpoint codec/pin-control indices for multiple stream or endpoint instances.

Representative complete address blocks:

- `dce_dc_hpo_dp_sym32_enc0_dispdec`, lines 13059-13150, and matching encoders 1-3 at lines 13225-13316, 13391-13482, and 13557-13648: each has 88 defines for DP 32-symbol stream encoder control, video MSA, SDP, audio, metadata, CRC, double-buffer, debug, and FIFO-register offsets.
- `dce_dc_hpo_dp_dphy_sym320_dispdec`, lines 13657-13736, and `dce_dc_hpo_dp_dphy_sym321_dispdec`, lines 13745-13824: each has 76 defines for PHY/link training, DPCD, debug, FIFO, control-symbol, MST, SDP, clock-ramp, and FEC-ready offsets.
- `azf0endpoint0_endpointind` through `azf0endpoint7_endpointind`, lines 14273-14872: each endpoint has 71 indirect codec indices for converter parameters, converter controls, pin controls, unsolicited response, channel allocation, ELD/data island packet fields, AC timing, LPIB snapshot/status, and DP audio controls.
- `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind`, lines 14873-15086: each input endpoint has 23 indirect codec and input pin-control indices.

## Control Flow

There is no direct software control flow. These definitions are compile-time constants consumed by driver code that performs register reads and writes through DCN register accessor macros and indirect-indexed register mechanisms.

The indirect control implications are hardware-oriented:

- Display stream setup code can select HPO stream mapping, route DP stream encoder inputs, program DP MSA/pixel format/SDP metadata/audio packets, and control APG/DME/VPG sideband packet generation by using these offsets.
- DP link-training and PHY code can address training-pattern, DPCD, FIFO, MST, FEC, and clock-ramp registers for the two visible HPO DP link/PHY instances.
- Audio code can traverse HDA/Azalia codec nodes, stream indices, endpoint pins, ELD/data-island packet state, CRC results, and LPIB snapshots using the `ix...` indirect index constants.
- Perfmon consumers can program counter control/state/value registers for DSC and HPO perfmon blocks.

Any sequencing, locking, polling, or read-modify-write behavior is outside this header. This chunk only supplies numeric addresses and indices.

## State Modeled By The Macros

The chunk models hardware register-address state rather than C runtime state. Important hardware state categories include:

- DSC state: remaining DSCC2 rate-control buffer fullness thresholds, debug-bus rotation, DSCCIF config, DSC top-level control/debug, and DSC perf counter values.
- HPO display state: HPO clock/hardware control, DP stream mapper controls, DP stream encoder clock/input/audio state, FIFO status/control, video MSA and pixel-format programming, horizontal blanking, SDP/GSP controls, audio SDP controls, metadata packet controls, CRC, debug, and double-buffer controls.
- Packet/audio sideband state: HDMI AFMT audio/infoframe/CRC/ramp/status controls; DP APG packet/audio CRC/status/memory power; DME memory/control; VPG generic packet, ISRC, MPEG, and memory-power controls.
- DP link and PHY state: link encoder controls, PHY pattern/DPCD/debug/FIFO/control-character/MST/SDP/FEC-ready and stream-clock ramp controls.
- DCHVM and VGA indexed state: display HVM control/status and legacy VGA sequencer, CRT, graphics, and attribute indices.
- Azalia/HDA audio state: codec root/function parameters, audio descriptors, sink information, stream buffer/cyclic-position registers, endpoint converter and pin controls, ELD/data island packet contents, DP audio control, CRC results, and input endpoint pin sensing/status.

## Dependencies

Useful interpretation depends on adjacent and companion headers:

- Bit masks and field shifts for these offsets are not in this offset header; they are expected in companion DCN 3.1.2 mask/shift headers.
- Higher-level register lists and access macros in AMD DC code use the `reg...` and `_BASE_IDX` pairs to bind these raw offsets to instance tables and register-access helpers.
- The `ix...` constants require the relevant indirect register access path for VGA/Azalia blocks; they are indices, not normal MMIO offsets.
- Address-block comments and base addresses are generated metadata. For `reg*` entries, the exported numeric offset and `_BASE_IDX` are the C-visible API, while the human-readable base address comments help validate instance grouping.
- The header guard opening and earlier macro families are outside this chunk; line 15089 only shows the final closing `#endif`.

## Risks And Edge Cases

- Manual edits are high risk because this is generated address data. A single incorrect hex offset, suffix, or `_BASE_IDX` can make driver code program the wrong hardware register.
- The first visible `regDSCC2_*` entries are a continuation from the previous chunk. Treating this range as a complete DSCC2 block would omit earlier PPS/error/rate-buffer offsets.
- Repeated encoder and endpoint blocks are structurally similar but use different suffixes and offset ranges. Copy/paste or generation mismatches between `ENC0..3`, `APG0..3`, `VPG5..9`, `DME5..9`, `AZF0STREAM0..15`, and `AZF0ENDPOINT0..7` would be easy to miss in review.
- `reg*` and `ix*` constants are not interchangeable. Using an indirect `ixAZ...` or VGA index with a direct MMIO accessor, or using a `reg...` offset through an indirect accessor, would target the wrong address space.
- `_BASE_IDX` values vary: many HPO top/HDMI-side blocks use base index `3`, while many DP stream/SYM32/link blocks use base index `2`. Consumers must preserve these base indices when constructing register tables.
- Several blocks expose status/debug/CRC/FIFO registers alongside control registers. Driver code must know from mask/shift documentation and hardware specs which offsets are read-only, write-one-to-clear, latched, or double-buffered; this chunk does not encode access semantics.
- The final `#endif` is part of the file structure. Any generated split/merge process must avoid duplicating or dropping the guard terminator.

## Unresolved Cross-Chunk References

- Lines before 12822 contain the start of the `dce_dc_dsc2_dispdec_dscc_dispdec` block. This chunk only includes the final DSCC2 fullness/debug entries from that block.
- Field-level definitions for all registers named here are outside this chunk, likely in DCN 3.1.2 mask/shift companion headers.
- Driver call sites that consume these constants are outside this header. The exact accessors, instance mapping, and sequencing for HPO, DSC, DP, VGA, and Azalia programming remain unresolved here.
- Any `reg*` blocks earlier in the file that correspond to non-HPO encoders, additional DSC instances, or other DCN units are outside the requested range and are needed for a full per-file map.
- The opening header guard and generated-file provenance comments are outside this chunk; this range only confirms that the file closes at line 15089.
