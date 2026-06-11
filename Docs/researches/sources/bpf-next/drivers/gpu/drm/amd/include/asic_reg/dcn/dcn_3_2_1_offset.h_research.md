# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h/chunk-bef6b79bc4ab-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h/chunk-bef6b79bc4ab-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h/chunk-bef6b79bc4ab-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h/chunk-bef6b79bc4ab-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h/chunk-bef6b79bc4ab-00005-of-00006_research.md` |
| 6 | 1310720-1481335 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h/chunk-bef6b79bc4ab-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bef6b79bc4ab-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

**Purpose:**  
Partial AMDGPU DCN 3.2.1 ASIC register-offset header. It maps symbolic `reg...` names to numeric MMIO/register offsets plus matching `reg..._BASE_IDX` macros. The visible chunk is pure preprocessor data: no functions, structs, inline logic, or runtime behavior.

**Important symbols/configuration:**  
- Include guard: `_dcn_3_2_1_OFFSET_HEADER`.
- Register macro pattern:
  - `#define regNAME 0x....`
  - `#define regNAME_BASE_IDX N`
- Visible register groups are organized by generated `// addressBlock:` comments, including:
  - DCCG/display clocking: `regDENTIST_DISPCLK_CNTL`, `regDPSTREAMCLK_CNTL`, `regDPPCLK*_DTO_PARAM`, `regDCCG_*`.
  - DMU/DMCUB control and mailboxes: `regDMCUB_REGION*`, `regDMCUB_INTERRUPT_*`, `regDMCUB_INBOX*`, `regDMCUB_OUTBOX*`, `regDMCUB_SCRATCH*`, `regDMCUB_CNTL`.
  - Display writeback: `regDWB_*`, `regMCIF_WB_*`.
  - VGA/MMHUBBUB and VM: `regVGA_*`, `regMMHUBBUB_*`, `regDCN_VM_*`.
  - Audio/Azalia: `regAZALIA_*`, `regAZF0STREAM*`, `regAZF0ENDPOINT*`.
  - HUBBUB/HUBP/HUBPREQ/HUBPRET/cursor blocks for instance 0 and start of instance 1.
- `BASE_IDX` values visibly vary between `0`, `1`, and `2`; some identical numeric offsets are reused with different base indices or semantic aliases, e.g. VGA indexed/data-style registers.

**Dependencies:**  
This chunk has no `#include`s and depends only on C preprocessor consumers understanding the AMDGPU register-access convention for `reg...` and `BASE_IDX`. It is likely paired with separate bitfield/mask headers, but those are not visible here.

**Integration role:**  
Driver code can include this header to access DCN 3.2.1 hardware registers by stable symbolic names instead of raw offsets. The `addressBlock` comments preserve hardware block grouping, while the `_BASE_IDX` companion macros let register-access helpers resolve the correct base aperture/table entry.

**Risks:**  
- Values are hardware ABI-like constants; changing offsets or base indices can silently break display, clocking, VM, DMCUB mailbox, audio, or writeback programming.
- Duplicate offsets are intentional in indexed/aliased register spaces; automated deduplication would be unsafe.
- The visible file is generated-looking and very large; hand edits risk drift from hardware definitions.
- This chunk ends mid-macro at `regCURSOR0_1_DMDATA`, so the file view is incomplete and cannot confirm final include-guard closure or later register groups.

**Study notes:**  
Read this as a register map, not executable code. The useful structure is the block ordering, repeated instance layout, and `BASE_IDX` pairing. For example, HUBP/HUBPREQ/HUBPRET/cursor instance 0 begins around offsets `0x05e5`-`0x0688`, while instance 1 begins around `0x06c1` and follows the same naming pattern with shifted offsets.

### Chunk 2: `chunk-bef6b79bc4ab-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

This chunk is a generated-style AMDGPU DCN 3.2.1 register offset header. It contains only C preprocessor `#define`s mapping display hardware register symbolic names to numeric register offsets plus matching `*_BASE_IDX` macros. There are no functions, types, control flow, includes, or field masks visible here.

Important symbol groups visible:

- `regHUBP2_*`, `regHUBPREQ2_*`, `regHUBPRET2_*`, `regCURSOR0_2_*`: HUBP pipe 2 surface, request, return, cursor, flip, prefetch, TTU/QoS, VM, memory power, and status registers.
- Equivalent pipe 3 groups: `regHUBP3_*`, `regHUBPREQ3_*`, `regHUBPRET3_*`, `regCURSOR0_3_*`.
- DPP pipeline groups for instances 0 through 3:
  - `regDPP_TOPn_*`: DPP control, soft reset, CRC, host read.
  - `regCNVC_CFGn_*`: pixel format, format control, color keying, pre-CSC coefficients, degamma/alpha.
  - `regCNVC_CURn_*`: cursor color/control conversion registers.
  - `regDSCLn_*`: scaler/filter ratios, taps, recout/MPC sizing, line buffer, memory power.
  - `regCMn_*`: color management, post-CSC, gamut remap, gamma correction LUT RAM A/B, HDR multiplier, coefficient format, debug.
- MPC groups:
  - `regMPCC0_*` through `regMPCC3_*`: blender/compositor plane selection, gains, background color, power, status.
  - `regMPC_*` and vupdate lock-set registers: global MPC clock/reset/CRC/pending/lock configuration.
  - Partial `regMPCC_OGAM0_*`: output gamma LUT, region, gamut remap registers.

Configuration pattern: most DCB/HUBP/DPP registers in this chunk use `*_BASE_IDX 2`; MPC/MPCC/OGAM registers use `*_BASE_IDX 3`. Comments annotate address blocks and base addresses, but the macros themselves provide the register index values used by driver register access code.

Dependencies are implicit: this file is meant to be included by AMD display driver code and paired with register access macros plus likely separate mask/shift headers. It is not useful alone because bitfield definitions and write/read helpers are not present in the chunk.

Integration role: this is hardware ABI data. Higher-level DCN code can refer to stable symbolic names instead of hard-coded numeric offsets when programming display planes, cursors, scaling, color conversion, gamma, blending, CRC, memory power, VM aperture, and flip timing.

Risks: any incorrect offset or `BASE_IDX` can cause reads/writes to the wrong MMIO register, producing display corruption, hangs, power-state bugs, or hard-to-debug timing failures. Gaps and nonmonotonic section ordering appear intentional, so automated cleanup or renumbering would be dangerous. The chunk begins and ends mid-file, so include guards, license text, complete generated context, and later `MPCC_OGAM1` definitions are not visible.

Study notes: treat this as generated register-map source rather than hand-authored logic. When tracing behavior, start from a higher-level AMDGPU DCN function that uses one of these `reg*` symbols, then pair the offset with the corresponding mask/shift definition to understand actual bit semantics.

### Chunk 3: `chunk-bef6b79bc4ab-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

Partial register-offset header for AMD DCN 3.2.1 display hardware. This chunk is a dense list of `#define` constants mapping symbolic register names to numeric MMIO/register offsets plus paired `_BASE_IDX` values.

Purpose:
- Provides register offset symbols for AMD DRM display code, especially MPC/MPCC color blocks, OPP output blocks, ABM backlight blocks, and related display pipeline units.
- The visible content is data-like ABI/hardware interface definition, not executable logic.

Important symbols/configuration:
- `regMPCC_OGAM1_*`, `regMPCC_OGAM2_*`, `regMPCC_OGAM3_*`: output gamma/gamut remap registers for MPCC OGAM instances. Includes LUT index/data/control, RAMA/RAMB region programming, RGB start/end/offset controls, and gamut remap coefficient registers.
- `regMPCC_MCM0_*` through `regMPCC_MCM3_*`: MCM shaper, 3D LUT, 1D LUT, RAMA/RAMB, and memory power control register offsets.
- `regMPC_OUT[0-3]_*`: output mux, denorm clamp/control, and output CSC coefficient/mode registers.
- `regABM0_*` through `regABM3_*`: adaptive backlight management/PWM, ambient/user/target/current backlight levels, ACE controls, luma statistics, histogram bins/results, and master lock registers.
- `regDPG[0-2]_*`, `regFMT[0-2]_*`, `regOPPBUF[0-1]_*`, `regOPP_PIPE[0-1]_*`, `regOPP_PIPE_CRC[0-1]_*`: output pixel processor pattern generator, formatter, output buffer, pipe control, and CRC registers.
- `_BASE_IDX` values are mostly `3` for MPC/MPCC/ABM blocks and `2` for OPP-related blocks in this chunk.

Dependencies:
- No includes or types are visible in this chunk; it only emits preprocessor constants.
- Consumers likely depend on exact macro names and values when building register tables or using AMD register access helpers elsewhere, but those call sites are not visible here.

Integration role:
- Acts as a hardware register map for generated or hand-written AMD display driver code.
- The address block comments group related registers by hardware instance and give visible base-address context, for example `dce_dc_mpc_mpcc_ogam2_dispdec` base `0x2f0`, `dce_dc_mpc_mpcc_mcm1_dispdec` base `0x240`, and OPP blocks with per-instance bases.
- The file is ABI/binary-tooling relevant because these offsets directly affect register reads/writes against GPU display hardware.

Risks:
- Any incorrect numeric offset, suffix, or `_BASE_IDX` can cause writes to the wrong hardware register.
- Repetitive macro families make copy/paste or generator drift hard to spot by review.
- The chunk begins mid-token/line with `0x178`, so this partial view cannot confirm surrounding context, include guards, license, or the preceding macro.
- Register families are instance-indexed by name, not by arrays or structures; consumers must keep instance selection consistent manually or through generated tables.

Study notes:
- Treat this file as generated hardware metadata, not business logic.
- Compare patterns across instances to detect anomalies: OGAM2 starts at `0x0164`, OGAM3 at `0x01c2`; MCM0 starts at `0x0453`, MCM1 at `0x04e3`, MCM2 at `0x0573`, MCM3 at `0x0603`.
- For driver debugging, focus on matching the symbolic register family to the display pipeline stage: MPCC color/gamut, MPC output CSC, ABM backlight/statistics, OPP formatter/buffer/CRC.
- Edits should be avoided unless sourced from the authoritative ASIC register database or generator output.

### Chunk 4: `chunk-bef6b79bc4ab-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

This chunk is a generated-style AMD DCN 3.2.1 register offset header. It exposes preprocessor constants mapping display hardware register names to MMIO/register offsets plus matching `_BASE_IDX` constants, almost all set to `2` in this visible range. The chunk is purely declarative: no functions, structs, includes, or runtime logic are visible.

Important symbol groups visible:

- OPP/FMT blocks: `regFMT2_*`, `regFMT3_*`, `regOPPBUF2_*`, `regOPPBUF3_*`, `regOPP_PIPE*_OPP_PIPE_CONTROL`, `regOPP_PIPE_CRC*_*`, `regDPG3_*`, `regDSCRM*_*`, `regOPP_TOP_*`.
- ODM/OPTC blocks: `regODM0_*` through `regODM3_*`, then large repeated OTG timing/control blocks `regOTG0_*` through `regOTG3_*`.
- DIO hotplug blocks: `regHPD0_*` through `regHPD4_*`.
- DisplayPort blocks: `regDP0_*` through visible `regDP4_*`, covering link control, MSA, DPHY, secondary packets, MST/MSE, DSC, ALPM, GSP, and AUX-less ALPM registers.
- DIG/HDMI/TMDS blocks: `regDIG0_*` through visible `regDIG4_*`, including DIG frontend/backend, HDMI packet/audio/ACR/infoframe/generic packet control, AFMT, TMDS, version, and force-disable registers.

Dependencies are implicit rather than textual. Code using this header likely depends on exact macro spelling and numeric offsets to populate AMD display register tables or to perform register access through driver macros elsewhere. This file also depends on hardware documentation/generated register databases being correct; the visible comments provide address block names and base addresses, but no bitfields or masks.

Integration role: this header is ABI/binary-tooling-relevant because these constants form the driver’s contract with DCN 3.2.1 hardware register layout. Higher-level display code can refer to symbolic names like `regOTG0_OTG_H_TOTAL` or `regDP0_DP_LINK_CNTL` instead of hard-coded offsets. Repeated numbered instances encode per-pipe/per-link register banks: for example OTG instances advance by visible address ranges, DP instances by link index, and DIG instances by encoder index.

Risks:

- Any incorrect offset can cause writes to the wrong hardware register, leading to display bring-up failures, link training problems, bad timing, interrupt issues, or difficult-to-debug hardware state corruption.
- The chunk begins mid-definition context and ends mid-`regDIG4_HDMI_ACR_44_1` line, so file guards, earlier register families, later DIG/DP definitions, and any generated provenance are not visible.
- The repeated macro pattern makes copy/paste or generator drift hard to spot manually; validation should compare against the authoritative register source rather than visual review.
- `_BASE_IDX` is consistently `2` here; if consumers index into register base arrays, a wrong base index would be as damaging as a wrong offset.

Study notes: read this as a register map, not algorithmic code. The main things to learn are the naming convention (`reg<instance>_<register>` plus `_BASE_IDX`), the grouping by `addressBlock` comments, and the hardware domains: OPP/FMT for output formatting, OPTC/OTG for timing generation, HPD for hotplug detection, DP for DisplayPort link/stream handling, and DIG/HDMI/TMDS for digital encoder output.

### Chunk 5: `chunk-bef6b79bc4ab-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

This chunk is a hardware register offset header for AMD DCN 3.2.1 display blocks. It contains only preprocessor `#define` constants mapping symbolic register names to numeric offsets plus companion `_BASE_IDX` values. The visible portion starts mid-file around DIG4 HDMI/TMDS registers and continues through DIO, DCIO, UNIPHY, panel power sequencing, DSC, and HPO DP/HDMI stream encoder register groups.

Important symbol patterns:
- `regDIG4_*`: HDMI ACR, AFMT, DIG backend, and TMDS control/status offsets around `0x24ab`-`0x24e6`.
- `regAFMT0_` through `regAFMT5_`: audio formatter packet, infoframe, CRC, ramp, status, source, and memory power registers.
- `regVPG0_` through `regVPG9_`: generic packet, ISRC, MPEG info, status, and memory power registers.
- `regDME0_` through `regDME9_`: DME control and memory control registers.
- `regDP_AUX0_` through `regDP_AUX4_`: AUX control, software/LS status/data, DPHY control/status, GTC sync, wake control.
- `regDC_I2C_*`: I2C/DDC arbitration, status, speed/setup, transactions, data, EDID detection, read interrupt.
- `regDIO_*`, `regDCIO_*`, `regDC_GPIO_*`: display I/O clocking, link control, GPIO/DDC/HPD/AUX pad controls, soft reset, memory power.
- `regDCIO_UNIPHY[0-4]_UNIPHY_MACRO_CNTL_RESERVED[0-57]`: dense reserved UNIPHY macro control address ranges.
- `regPANEL_PWRSEQ_*`, `regBL_PWM_*`: panel power sequencing and backlight PWM controls.
- `regDSCC[0-3]_`, `regDSCCIF[0-3]_`, `regDSC_TOP[0-3]_`: DSC configuration, PPS registers, status, errors, rate buffer fullness, memory power, debug.
- `regHPO_*`, `regDP_STREAM_ENC[0-3]_`, `regAPG[0-3]_`, `regDP_SYM32_ENC[0-3]_`: high-performance output, DP stream/audio packet generation, and 32-symbol DP encoder controls.

Configuration is encoded as constants rather than data structures. Comments mark `addressBlock` names and base addresses; the macros then expose register offsets and `_BASE_IDX` selectors. Most visible registers use `_BASE_IDX 2`; HPO top/stream mapper and HDMI stream encoder AFMT/VPG/DME5 use `_BASE_IDX 3`.

Dependencies are purely C-preprocessor level in this chunk. Consumers are expected to include this header and pass these symbolic offsets/base indices to lower-level AMD DRM register access helpers, but those helpers are not visible here.

Integration role: this file is part of the hardware ABI boundary between the driver and DCN 3.2.1 display hardware. The constants let higher-level display, audio, AUX/I2C, DSC, GPIO, panel power, and DP/HDMI encoder code refer to registers by stable names instead of raw offsets.

Risks:
- Any incorrect offset or `_BASE_IDX` can target the wrong MMIO register, causing display, audio, AUX/I2C, power sequencing, or link-training failures.
- The repetitive generated-style layout makes copy/paste or generation drift hard to spot in review.
- Macros are untyped and globally visible, so name collisions or accidental misuse are compile-time-light but hardware-impacting.
- This chunk is partial; surrounding include guards, generation metadata, and related mask/shift definitions are not visible.

Study notes: read register groups by block and instance number. Many blocks repeat with fixed offset strides, e.g. AFMT/VPG/DME instances for DIG0-DIG4 and HPO stream encoders. For binary/tooling work, treat these names and values as hardware contract data: preserve exact hex values, suffixes, and `_BASE_IDX` pairing.

### Chunk 6: `chunk-bef6b79bc4ab-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

Partial view of a generated AMD DCN 3.2.1 register-offset header. This chunk contains only preprocessor constants mapping hardware register/index names to numeric offsets and base-index selectors. There is no executable logic, data structure definition, or inline helper code visible.

Purpose: expose symbolic names for MMIO/register-table access in AMDGPU display code. The visible registers cover HPO DisplayPort link/symbol encoder blocks, DP DPHY SYM32 blocks, HD Audio/Azalia controller and endpoints, legacy VGA indexed registers, audio descriptor/sink-info indices, CRC result indices, stream latency/FIFO counters, and repeated Azalia F0 endpoint/input-endpoint register sets.

Important symbols/configuration:
- `regDP_SYM32_ENC3_*`: DP SYM32 encoder instance 3 registers for video FIFO, MSA, pixel format, SDP/GSP packets, audio SDP, CRC, stream control, panel replay, memory power, and spare registers. Most use `_BASE_IDX 2`.
- `regDP_LINK_ENC0_*`, `regDP_LINK_ENC1_*`: HPO DP link encoder clock/spare registers.
- `regDP_DPHY_SYM320_*`, `regDP_DPHY_SYM321_*`: DPHY SYM32 control/status, VC rate/SAT state, test-pattern, PRBS seed, custom pattern, error, symbol override, and CRC registers.
- `regCORB_*`, `regRIRB_*`, `regIMMEDIATE_*`, `regDMA_POSITION_*`: Azalia/HDA controller command/response ring and DMA position registers.
- `regAZSTREAM0_*` through `regAZSTREAM7_*`: output stream descriptor control, buffer, format, BDL pointer, and LPIB alias offsets.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: legacy VGA sequencer, CRT controller, graphics, and attribute indexed-register constants.
- `ixAZALIA_F2_*`, `ixAZF0*`: indexed Azalia codec, endpoint, stream, CRC, descriptor, sink-info, and input endpoint constants.
- Repeated endpoint blocks `ixAZF0ENDPOINT0_*` through `ixAZF0ENDPOINT7_*` share identical local offsets, suggesting per-endpoint indexed register windows.
- Repeated input endpoint blocks `ixAZF0INPUTENDPOINT0_*` through `ixAZF0INPUTENDPOINT7_*` likewise share identical local offsets.

Dependencies/integration role: consumers likely include this header to build ASIC-specific register tables or to pass symbolic register offsets into AMDGPU register read/write macros. The paired `_BASE_IDX` constants indicate which register base aperture/table should be used for address resolution. The `reg*` constants are direct register offsets; the `ix*` constants are indexed-register addresses.

Risks:
- Any incorrect constant silently targets the wrong hardware register, which can break display link training, audio, CRC diagnostics, power control, or legacy VGA behavior.
- Duplicate numeric offsets are intentional in some blocks, e.g. multiple views of packed HDA registers at the same offset, so automated duplicate detection must account for aliases.
- The repeated endpoint/register-window patterns are easy to edit inconsistently by hand; this file should be treated as generated or spec-derived.
- This chunk begins mid-file and ends at `#endif`; include guards, generation metadata, and earlier register ranges are not visible here.

Study notes:
- Read names by hierarchy: `regDP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` means register-space symbol for DPHY SYM32 instance 1 CRC status.
- `reg..._BASE_IDX` values are as important as offsets for address calculation.
- `ix...` names represent indexed register offsets rather than ordinary `reg...` MMIO-style symbols.
- The Azalia/HDA section mirrors common audio hardware concepts: CORB/RIRB command rings, stream descriptors, BDL pointers, LPIB snapshots, codec converter controls, pin controls, audio descriptors, channel allocation, and sink info.
