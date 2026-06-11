# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h/chunk-af544efc160b-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h/chunk-af544efc160b-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h/chunk-af544efc160b-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h/chunk-af544efc160b-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h/chunk-af544efc160b-00005-of-00006_research.md` |
| 6 | 1310720-1544522 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h/chunk-af544efc160b-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-af544efc160b-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

**Purpose:**  
This generated-style AMDGPU DCN 3.1.4 register offset header maps symbolic register names to numeric offsets and base-index selectors. The visible chunk covers display/audio hardware blocks including Azalia/HDA audio controller, VGA legacy registers, DCCG clocking, DMU/DMCU/DMCUB control, interrupt routing, MMHUBBUB/writeback, and DC perfmon blocks.

**Important symbols/configuration:**  
- Header guard: `_dcn_3_1_4_OFFSET_HEADER`.
- `reg...` macros define MMIO-style register offsets plus paired `reg..._BASE_IDX` macros.
- `ix...` macros define indexed-register offsets, especially Azalia codec, endpoint, stream, VGA sequencer/CRTC/graphics/attribute, sink info, CRC, and audio descriptor indices.
- Base-index values visible are mainly `0`, `1`, and `2`, likely selecting register base arrays used by AMD register access macros.
- Repeated Azalia endpoint definitions exist for output endpoints `0..7`, input endpoints `0..7`, and streams `0..15`.
- DCCG symbols include pixel/stream/audio DTOs, PHY PLL pixel resync controls, DSC/DPP clock DTO controls, global timing counter registers, and clock-gating controls.
- DMU/DMCU/DMCUB symbols include power-gating domains, firmware RAM access, interrupt masks/status, mailbox/inbox/outbox registers, scratch registers, secure control, memory regions, and GPINT data registers.
- Interrupt routing symbols include many `*_INTERRUPT_DEST` macros for display sub-blocks such as DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC, OTG, DIG, HPD, AZ, AUX, DSC, and HPO.

**Dependencies:**  
This header has no C declarations, includes, types, functions, or runtime dependencies in the visible chunk. It depends structurally on consumers knowing how to combine these offsets and base indices with AMDGPU/DC register access helpers and bitfield headers. The MIT license and AMD copyright are included.

**Integration role:**  
The file is an ASIC-specific register map for DCN 3.1.4. Driver code can refer to stable symbolic names instead of raw numeric offsets when programming display clocks, audio endpoints, VGA compatibility paths, power management, interrupts, writeback buffers, and microcontroller/DMCUB interfaces. The paired `_BASE_IDX` macros are important because identical-looking offsets may belong to different register base spaces.

**Risks:**  
- Offset macros are hardware ABI: wrong values can cause invalid MMIO access, display/audio failure, firmware communication breakage, or hard-to-debug power/interrupt issues.
- Many aliases intentionally share the same offset, for example some Azalia CORB/RIRB fields and VGA indexed/data registers. Consumers must rely on the correct semantic symbol and bit definitions.
- The chunk is partial; later registers or closing `#endif` are not visible, so completeness cannot be verified here.
- Repetition across endpoints/streams creates copy-paste risk if manually edited. This should be treated as generated or source-of-truth-derived data.

**Study notes:**  
Read this as a register vocabulary, not executable logic. Start by grouping symbols by `// addressBlock` comments, then trace consumers that reference specific `reg*` or `ix*` names. Pay special attention to `_BASE_IDX`, because offset alone is insufficient to identify the final hardware address space. For audio work, focus on `AZALIA`, `AZF0STREAM*`, `AZF0ENDPOINT*`, and input endpoint blocks. For display clocking, focus on `DCCG`, `DTO`, `PIXCLK`, `SYMCLK`, `DPPCLK`, `DSCCLK`, and `DTBCLK` symbols. For firmware and DMCUB paths, focus on `DMCU_*`, `DMCUB_*`, inbox/outbox, scratch, interrupt, and memory-region registers.

### Chunk 2: `chunk-af544efc160b-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

This chunk is a partial view of a generated AMD DCN 3.1.4 register-offset header. It defines preprocessor constants mapping hardware register symbolic names to MMIO register offsets, with a paired `*_BASE_IDX` macro for each register. In this visible region, every base index is `2`.

Important register groups visible:

- `AZALIA_*`: display HDA/Azalia audio CRC controls/results, codec root parameters, stream index/data registers for streams 8-15, and input endpoint index/data registers for endpoints 0-7.
- `DCHUBBUB_*` and `DCN_VM_*`: display hub memory/VM configuration, framebuffer/AGP/HBM aperture locations, DCC stats, compbuf/DET control, arbitration watermarks A-D, clock/reset/status/debug, timeout detection, and VM contexts 0-15 with page-table base/start/end plus fault status/address registers.
- `HUBP{0..3}_*`, `HUBPREQ{0..3}_*`, `HUBPRET{0..3}_*`, `CURSOR0_{0..3}_*`: repeated per-plane display hub pipeline register blocks for surface config, tiling, viewport, surface addresses, flip control, prefetch/timing/QoS parameters, cursor metadata, memory power state, and read-line/interrupt status.
- `DC_PERFMON5` through `DC_PERFMON10`: performance counter/control/value registers tied to hubbub, hubp, and DPP blocks.
- `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`: DPP0 display pipe registers for control/reset/CRC, color conversion, cursor color, scaler, color management, gamma/blend/shaper LUTs, 3D LUT, memory power, and debug.
- The chunk ends at the start of `DPP_TOP1_*`, so DPP1 coverage is incomplete here.

Dependencies are implicit: this header is intended to be included by AMDGPU/DC display code that uses symbolic `reg...` names in register read/write tables or macros. No functions, structs, includes, or include guards are visible in this chunk.

Integration role: these constants form the ABI-like mapping between driver source and DCN 3.1.4 display hardware. Higher-level DC code can use chip-family-specific register lists without hard-coding numeric offsets at call sites.

Risks:

- The file is purely macro-based, so wrong offsets compile cleanly but can program the wrong hardware register.
- Repeated per-instance blocks are regular but not identical in offset spacing; edits should be generated or mechanically verified, not hand-adjusted.
- `*_BASE_IDX` being uniformly `2` matters for register access helpers; changing it would affect address-base selection.
- This chunk starts and ends mid-file, so include guards, generation metadata, earlier/later register ranges, and any aliasing cannot be assessed from this view alone.

Study notes: read this as a register map, not behavioral code. The meaningful structure is the address-block comments plus macro naming pattern: hardware block, instance number, functional unit, register name, offset, and base index.

### Chunk 3: `chunk-af544efc160b-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

**Purpose:**  
This chunk is a generated AMD DCN 3.1.4 register-offset header. It maps display hardware register names to numeric MMIO/register offsets and companion `_BASE_IDX` constants, almost all set to `2`. The visible region covers DPP pipes 1-3, OPP/FMT/DPG/CRC blocks 0-3, ODM input blocks 0-3, and the beginning of OTG0 timing registers.

**Important Symbols / Configuration:**  
The file consists of `#define` constants only. Major visible groups:

- `regDPP_TOP{1,2,3}_*`: DPP control, reset, CRC, host-read registers.
- `regCNVC_CFG{1,2,3}_*` and `regCNVC_CUR{1,2,3}_*`: pixel format, color keying, pre-CSC, cursor, pre-degamma/realpha controls.
- `regDSCL{1,2,3}_*`: scaler coefficients, scale ratios, filter init, recout, line buffer, memory power, OBUF controls.
- `regCM{1,2,3}_*`: color-management pipeline registers including post-CSC, gamut remap, gamma correction, blend gamma, shaper LUTs, 3D LUT, HDR multiplier, memory power/status, and debug access.
- `regDC_PERFMON11` through `regDC_PERFMON14`: perf counter and perf monitor control/value registers.
- `regFMT{0,1,2,3}_*`: output formatter clamp, dither, bit depth, 420/422, stereo controls.
- `regDPG{0,1,2,3}_*`: display pattern generator controls, dimensions, colors, status.
- `regOPPBUF{0,1,2,3}_*`, `regOPP_PIPE{0,1,2,3}_*`, `regOPP_PIPE_CRC{0,1,2,3}_*`: OPP buffer, pipe control, and CRC result/control registers.
- `regDSCRM{0,1,2,3}_DSCRM_DSC_FORWARD_CONFIG`: DSC forward configuration.
- `regODM{0,1,2,3}_OPTC_*`: ODM/OPTC input selection, format, width, clock, memory config.
- `regOTG0_OTG_*`: start of timing generator horizontal/vertical timing and trigger registers.

**Dependencies:**  
This header has no visible includes, types, functions, or conditional compilation in the chunk. Its dependency is naming compatibility with other generated AMDGPU/DCN register headers that likely provide masks, shifts, register lists, or macro consumers. The comments expose hardware address-block names and base addresses, which consumers may use for validation but not programmatically here.

**Integration Role:**  
Driver code can include this file to refer to hardware registers by stable symbolic names instead of literal offsets. The repeated indexed naming pattern lets shared display code address replicated hardware pipes by selecting the correct macro set for DPP/CM/DSCL/FMT/OPP/ODM instance numbers. `_BASE_IDX` constants likely feed register-access helper macros that combine offset and register base space.

**Risks:**  

- This is ABI/hardware-interface data: wrong offsets can cause writes to unrelated display registers.
- The chunk begins and ends mid-file; the first visible line is incomplete context, and the final `regOTG0_OTG_STEREO_FORCE_NEXT_EYE_BASE_IDX` line is truncated in the prompt.
- The register ranges are highly repetitive. Manual edits would be error-prone; generation source should be preferred.
- Consumers must not assume all blocks are contiguous: visible gaps exist between some register offsets.
- All visible `_BASE_IDX` values are `2`; changing that pattern without hardware/source validation would be risky.

**Study Notes:**  

- Treat this as a declarative register map, not logic.
- The naming convention encodes block, instance, and register: e.g. `regCM2_CM_3DLUT_DATA` is CM block instance 2, 3D LUT data register.
- DPP instances 1-3 have parallel CNVC, DSCL, CM, and perfmon blocks.
- OPP/FMT/DPG/CRC instances 0-3 are grouped separately from DPP.
- ODM/OPTC and OTG registers appear later, showing this file spans multiple display pipeline stages from plane processing through output timing.

### Chunk 4: `chunk-af544efc160b-00004-of-00006`

## Chunk Notes: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

This chunk is a pure register-offset header for DCN 3.1.4 display hardware. It defines `#define reg...` MMIO offsets plus matching `..._BASE_IDX` macros, grouped by `// addressBlock:` comments. There is no executable logic here; its value is the hardware register map consumed elsewhere by low-level display code.

**Purpose**
- Maps named hardware registers to fixed offsets for display-controller blocks.
- Encodes repeated per-instance register banks for multiple pipelines/links.
- Acts as ABI-like source data for driver code: if an offset is wrong, downstream register programming is wrong.

**Important symbols / configuration visible in this chunk**
- OTG/OPTC timing generator banks:
  - Partial `OTG0_*` continuation, then full `OTG1_*`, `OTG2_*`, `OTG3_*`.
  - Symbols cover timing, blanking/sync, interrupt positions, CRC windows/data, stereo, snapshot, double-buffer/update lock, DRR, GSL/global sync, DSC start, pipe update status.
- OPTC misc / perf:
  - `regGSL_SOURCE_SELECT`, `regOPTC_CLOCK_CONTROL`, `regODM_MEM_PWR_*`, `regDC_PERFMON15_*`.
- DIO / control-plane blocks:
  - I2C/DDC: `regDC_I2C_*`.
  - DIO misc/scratch/power/link control: `regDIO_*`.
  - Hotplug detect banks: `regHPD0_*` through `regHPD4_*`.
  - DP AUX engines: `regDP_AUX0_*` through `regDP_AUX4_*`, including `AUX_GTC_SYNC_*`.
- DIG / audio / packet generation / DP link blocks:
  - For instances 0..3: `regVPGn_*`, `regAFMTn_*`, `regDMEn_*`, `regDIGn_*`, `regDPn_*`.
  - `DIGn_*` includes HDMI/TMDS, generic packet, CRC, frontend/backend enable, ACR/audio.
  - `DPn_*` includes link control, MSA, DPHY training/CRC/scrambling, secondary packets, MSE/MSO/DSC, ALPM/AUXless ALPM.
- Every visible register has `..._BASE_IDX 2`, which is likely a constant selector used by the access macro layer.
- `addressBlock` comments and `base address:` comments document logical hardware blocks; the numeric register values are absolute offsets in this header.

**Dependencies**
- This header depends only on the preprocessor.
- It is designed to be consumed by other AMD DRM/DCN source that performs register reads/writes.
- Practical pairing is with field-definition headers (`shift`/`mask` style files) and register access macros/functions, though those are not shown in this chunk.

**Integration role**
- Central source of truth for register naming and addressing for a large subset of the display engine.
- Repetition across `OTG1..3`, `DIG0..3`, `DP0..3`, `AUX0..4`, `HPD0..4` shows how higher-level code can index per-pipe/per-link hardware instances while still using concrete symbolic offsets.
- The register families line up with major display subsystems:
  - timing generation,
  - hotplug/DDC/AUX sideband transport,
  - HDMI/TMDS packet/audio formatting,
  - DisplayPort main-link transport and training.

**Risks**
- This is high-fragility data: a single bad offset silently misprograms hardware.
- The file is highly repetitive, so copy/paste or generation errors are hard to spot by inspection.
- `base address` comments and actual numeric offsets are separate sources of structure; drift between them would be dangerous.
- The chunk is partial:
  - it starts mid-`OTG0` block,
  - it ends mid-`regDP3_*` block,
  so completeness cannot be assessed from this view alone.

**Study notes**
- Read it as a generated register catalog, not handwritten logic.
- The fastest way to understand it is by block family:
  - `OTG*` for timing/output generator,
  - `HPD*` for hotplug,
  - `DP_AUX*` for AUX channel,
  - `DIG*` for HDMI/TMDS digital output formatting,
  - `DP*` for DisplayPort link engine,
  - `AFMT*`/`VPG*`/`DME*` for audio and packet sub-blocks.
- Repeated suffix sets across numbered instances are the key pattern; compare instance-local names, not just raw offsets.
- Any code research on behavior will need the consuming source plus field-definition headers, because this file gives addresses only, not bit meanings.

### Chunk 5: `chunk-af544efc160b-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

This chunk is a partial register-offset map for AMD DCN 3.1.4 display hardware. It contains only `#define` constants: MMIO register addresses plus matching `*_BASE_IDX` values, grouped by `// addressBlock:` comments that identify hardware sub-blocks and their base-address domains. There is no executable logic here; its role is to provide the numeric register namespace that lower-level DRM/AMDGPU code uses to program display IP blocks.

Important visible symbol families:
- Legacy DP/DIG pipeline blocks for instance 3/4: `regDP3_*`, `regDIG4_*`, `regDP4_*`, plus companion packet/audio blocks `regVPG4_*`, `regAFMT4_*`, `regDME4_*`.
- DCIO and GPIO/control plumbing: `regDCIO_*`, `regDC_GPIO_*`, `regUNIPHY*_*`, `regPWRSEQ0_*`, `regPWRSEQ1_*`.
- DSC and perfmon blocks: `regDSC_TOP0..3_*`, `regDSCCIF0..3_*`, `regDSCC0..3_*`, `regDC_PERFMON17..21_*`.
- Display writeback / color pipeline: `regDWB_*`, `regFC_*`, `regDCHVM_*`.
- HPO DP path blocks for newer high-performance output: `regDP_STREAM_ENC0..2_*`, `regAPG0..2_*`, `regVPG5..7_*`, `regDP_SYM32_ENC0..2_*`, `regDP_LINK_ENC0..1_*`, `regDP_DPHY_SYM320/321_*`.

Dependencies and integration role:
- This header depends structurally on companion register-field headers elsewhere in the ASIC register tree; offsets alone are not enough to program hardware without masks/shifts.
- Driver code that performs register reads/writes will include this file to resolve block-relative names to fixed addresses.
- The `addressBlock` comments are important integration metadata: they show which IP block each offset belongs to, and repeated families across instances expose the driver’s multi-pipe replication model.
- `*_BASE_IDX` is uniformly `2` in the visible chunk, so consumers likely combine the offset with a shared register-base table rather than hardcoding per-block BAR math in each callsite.

Risks:
- This file is effectively hardware ABI data. Any wrong offset, wrong instance number, or wrong ASIC-version pairing would misprogram the display engine.
- The many repeated blocks are easy to misuse when porting code between instances (`DP3` vs `DP4`, `DSCC0` vs `DSCC1`, `ENC0` vs `ENC1/2`).
- Large runs of `UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` and similar reserved registers expose opaque hardware space; touching them from code without documentation would be high risk.
- This chunk is truncated mid-definition at `regDP_SYM32_ENC2_*`, so it is not a complete view of the file.

Study notes:
- Naming pattern is consistent: `reg<instance>_<register>` for offsets, same name plus `_BASE_IDX` for the register-base selector.
- The visible block layout shows both older DIG/DP transmit blocks and newer HPO DP encoder/symbol-encoder blocks coexisting in the same ASIC map.
- For understanding behavior, the most useful next files would be the matching mask/shift headers and the DCN 3.1.4 source files that reference these macros; this header alone tells you address topology, not field semantics.

### Chunk 6: `chunk-af544efc160b-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

**Purpose:** Partial view of a generated-style AMDGPU DCN 3.1.4 register offset header. It maps symbolic register names to numeric MMIO/register offsets plus matching `_BASE_IDX` selectors. This chunk covers DisplayPort/HDMI high-performance output blocks, MPC/MPCC color/composition blocks, ABM backlight blocks, DPIA MU, and HDA audio controller/endpoint aliases.

**Important symbols/configuration:**
- HPO DP stream encoder 3: `regDP_STREAM_ENC3_*`, `regAPG3_*`, `regDME8_*`, `regVPG8_*`, `regDP_SYM32_ENC3_*`.
- MPC/MPCC composition: `regMPCC0_*` through `regMPCC3_*`, with repeated top/bottom selection, gain, background color, memory power, and status registers.
- MPCC output gamma blocks: `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*`, including LUT index/data/control, RAMA/RAMB piecewise region controls, offsets, gamut remap modes, and remap coefficients.
- MPC global/output color controls: `regMPC_*`, `regMPC_OUT0_*` through `regMPC_OUT3_*`, CRC, soft reset, pending status, update locks, output muxes, denorm clamps, and CSC coefficients.
- RMU/color LUT blocks: `regMPC_RMU0_*`, `regMPC_RMU1_*`, including shaper LUTs and 3D LUT programming registers.
- ABM blocks: `regABM0_*` through `regABM3_*`, covering PWM/user/ambient/target/current levels, ACE controls, luma statistics, histogram bins/results, and master lock.
- Audio/HDA aliases: `regAZCONTROLLER1_*`, `regAZENDPOINT1_*`, `regAZINPUTENDPOINT1_*`; several names intentionally share the same offset.
- `_BASE_IDX` is consistently `2` for the visible HPO DP stream encoder 3 region before MPC, and `3` for the later MPC/HPO/ABM/DPIA/HDA regions.

**Dependencies:** This header depends on consumers using the exact macro naming convention expected by AMD display register tables and access macros. It provides offsets only; field masks/shifts and register programming logic must come from other headers/source not shown here.

**Integration role:** These definitions are ABI/binary-tooling-relevant for low-level GPU display programming: wrong offsets would make the driver read/write incorrect hardware registers. The address block comments document hardware grouping and base addresses, while the macros provide compact indexed offsets consumed by driver register lists.

**Risks:**
- The chunk starts mid-token (`ne regDP...`), so the first visible line is incomplete and should not be treated as valid standalone source.
- Many registers are repeated by instance with predictable offsets; manual edits are high risk because a single typo can silently target the wrong display pipe/color/audio block.
- Some symbolic registers intentionally alias the same numeric offset, especially HDA CORB/RIRB/immediate command registers; deduplication tools must preserve names, not just values.
- The file ends with `#endif`, but the opening guard is outside this chunk.

**Study notes:** Read this as a hardware register map, not executable logic. The useful patterns are address-block grouping, instance suffixes (`0..3`, `8`, `9`, `22`, `23`), and paired `regNAME`/`regNAME_BASE_IDX` macros. For compiler or tooling work, this is a dense macro corpus useful for testing preprocessing, symbol indexing, duplicate-value handling, and generated-header navigation.
