# Chunk Research: chunk_d2fb61b25e2d_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 12734-15425

## Scope

This chunk is a generated-style AMD DCN 4.1.0 ASIC register offset header segment. It contains no functions, structs, enums, or executable C statements. Its API surface is a dense sequence of preprocessor constants mapping named display/audio hardware registers and indirect debug indexes to numeric offsets, plus matching `*_BASE_IDX` constants for direct register macros.

The requested range starts inside `dcn_dcec_hpo_dp_stream_mapper_dispdec`: line 12734 is the trailing `regDP_STREAM_MAPPER_CONTROL1_BASE_IDX`, followed by `CONTROL2` through `CONTROL5`. The block declaration and first controls are in the previous chunk. The range ends exactly at `ixMPCC_MCM3_ID12_MPCC_MCM_SECOND_GAMUT_REMAP`; the next block, `otg0_otgdebugind`, starts after this chunk at line 15427.

The range contains 2,353 `#define` lines: 1,245 register/index names and 1,108 `*_BASE_IDX` companion macros.

## APIs And Data Defined

The chunk defines C preprocessor constants used by AMDGPU display code and generated register-access tables. Normal `reg*` names represent MMIO register offsets; `reg*_BASE_IDX` names identify the register base/aperture index that access helpers use alongside the offset. `ix*` names represent indirect/debug index IDs and do not have `*_BASE_IDX` companions in this range.

Major direct register groups:

- HPO HDMI and FRL/stream encoder blocks: `regHDMI_LINK_ENC_*`, `regHDMI_FRL_ENC_*`, `regHDMI_STREAM_ENC_*`, `regAFMT4_*`, `regDME4_*`, `regVPG4_*`, and `regHDMI_TB_ENC_*`, all using base index 3.
- HPO DP stream encoders 0-3: `regDP_STREAM_ENC{0..3}_*`, `regAPG{0..3}_*`, `regDME{5..8}_*`, `regVPG{5..8}_*`, and `regDP_SYM32_ENC{0..3}_*`. These use base index 2.
- HPO DP link/PHY blocks: `regDP_LINK_ENC{0..3}_*` and `regDP_DPHY_SYM32{0..3}_*`, also base index 2.
- Display link power/control and DPCS system blocks: `regDLPC_*`, `regDPCSSYS_CR{0..3}_*`, and `regRDPCSTX{0..3}_*`.
- Host HDA/AZ audio controller and streams: `regAZCONTROLLER0_*`, `regAZENDPOINT0_*`, `regAZINPUTENDPOINT0_*`, `regAZROOT0_*`, and `regAZSTREAM{0..7}_0_*`, mostly base index 0 with alias registers using base index 1.
- DCEC HDA/AZ audio controller and streams: generic HDA registers such as `regGLOBAL_CAPABILITIES`, plus `regAZCONTROLLER1_*`, `regAZENDPOINT1_*`, `regAZINPUTENDPOINT1_*`, `regAZROOT1_*`, and `regAZSTREAM{0..7}_1_*`, using base index 3.

Indirect/debug index groups:

- CNVC and CM debug IDs: `ixID*_CNVC_*` and `ixID*_CM_*`.
- Writeback and MPC/MPCC debug IDs: `ixID*_WB_*`, `ixID*_MPC_OUT*`, and `ixMPCC{0..3}_*`.
- MPCC OGAM/MCM debug IDs: `ixMPCC_OGAM{0..3}_*` and `ixMPCC_MCM{0..3}_*`.

Several names intentionally share the same numeric offset because they address different fields or aliases within the same hardware register. Examples visible here include HDA CORB/RIRB control/status/size registers, immediate command data/index registers, AZ stream `FIFO_SIZE` and `FORMAT`, and stream link-position alias registers.

## Control Flow

There is no direct runtime control flow in this chunk. The preprocessor simply exposes constants to any translation unit that includes this header.

Runtime behavior is introduced by consumers outside this file. Driver code selects these macros when programming DCN 4.1.0 display hardware paths: HDMI FRL/TB, DP HPO stream/link/symbol encoders, DPCS transmitter lanes, HDA audio controllers/streams, and debug/diagnostic muxes. Access helpers combine a `reg*` offset with the associated `*_BASE_IDX` to read or write the correct register space.

The visible layout encodes repeated hardware instances rather than branches:

- DP stream, APG, DME, VPG, SYM32, link, DPHY, DPCSSYS CR, and RDPCSTX blocks are repeated for instances 0-3 with monotonically increasing base addresses.
- HDA stream descriptors are repeated for streams 0-7 in two address spaces: host HDA (`*_0`, base indexes 0/1) and DCEC HDA (`*_1`, base index 3).
- MPCC debug IDs are repeated for MPCC instances 0-3.

## State And Data Effects

The header itself has no storage and mutates no software state. All values are compile-time constants.

The constants are stateful in their hardware meaning. Consumers can use these addresses to control or observe:

- HDMI HPO link/FRL/TB encoder configuration, packet generation, ACR, CRC, encryption, FIFO status, and memory power controls.
- DP HPO stream encoder muxing/audio, APG packet/audio info generation, VPG generic packets, DME controls, SYM32 video MSA/SDP/CRC/ALPM/memory-power controls, and DPHY training/SST/MST/FEC/interrupt/status registers.
- DPCS transmitter control and PLL update override registers.
- HDA command rings, response rings, immediate command interfaces, DMA position buffers, wall-clock aliases, and output stream descriptor registers.
- Display debug snapshots for CNVC, CM, writeback, MPC OCSC, MPCC, OGAM, and MCM.

Because this file is only offsets, all locking, ordering, polling, reset sequencing, register field masks, and side-effect management must be supplied by consuming code and related mask/shift headers.

## Dependencies

This chunk depends on the broader generated register header contract used by AMD display code:

- Register access macros elsewhere must know how to interpret `regFOO` plus `regFOO_BASE_IDX`.
- Field mask/shift definitions for these registers are not in this offset header; they are expected in sibling DCN 4.1.0 mask/shift headers or generated register lists.
- The address block comments and base-address comments document the generator's hardware block grouping, but they are comments only and are not compiled.
- Consumers must include this file in contexts where macro names like `regDP_SYM32_ENC0_DP_SYM32_ENC_CONTROL` and `ixMPCC0_ID01_MPCC_SEL_DB` do not collide with other ASIC-generation headers.
- Hardware correctness depends on the DCN 4.1.0 register map, including the base-index spaces 0, 1, 2, and 3 that appear in this chunk.

## Risks And Invariants

- Chunk boundaries are not semantic C boundaries. The start is a continuation of the DP stream mapper block, and the end precedes the OTG debug-index blocks. Per-file summaries must merge these edges with adjacent chunk reports.
- Numeric offsets and base indexes are the primary invariant. Changing either side of a `reg*`/`reg*_BASE_IDX` pair can redirect reads/writes to the wrong hardware aperture.
- Instance repetition is regular but not interchangeable. Stream encoder instances, APG/DME/VPG numbering, DPHY numbering, DPCS lanes, HDA stream indexes, and MPCC debug IDs must remain aligned with hardware instance numbering.
- Alias offsets are intentional. Deduplicating or "fixing" repeated numeric values would be risky because repeated offsets often represent separate fields in the same HDA register or explicit alias windows.
- The empty `dcn_dcec_dio_hdcp1kp_pkdbdec` block at lines 15222-15225 declares only an address block/base comment with no macros in this slice. A tool that expects every block to define at least one register would mis-handle it.
- `ix*` indirect/debug constants use small local indexes beginning at zero or one, while `reg*` constants use MMIO offset spaces. Mixing these categories in generated tables or accessors would be a serious bug.
- Base index values vary across adjacent subsystems. Host HDA uses base indexes 0/1, HPO DP uses 2, and HDMI/DCEC HDA use 3; code that assumes one base index for the whole chunk would be wrong.

## Unresolved Cross-Chunk References

- The `dcn_dcec_hpo_dp_stream_mapper_dispdec` block begins before line 12734, including the block comment and `regDP_STREAM_MAPPER_CONTROL0`/`CONTROL1` offset definitions.
- The next debug-index families begin after line 15425 with `otg0_otgdebugind`; those are outside this report.
- Sibling mask/shift headers for the registers named here are outside the requested range.
- Call sites that use these constants through AMDGPU register access helpers are outside this header chunk.
- The generator or authoritative source that produced this offset map is not visible here, so this report cannot validate the numeric offsets against hardware documentation.
