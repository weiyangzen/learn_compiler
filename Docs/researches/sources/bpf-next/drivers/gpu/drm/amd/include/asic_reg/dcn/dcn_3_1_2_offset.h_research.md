# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h/chunk-d1a0aa8cb7e4-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h/chunk-d1a0aa8cb7e4-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h/chunk-d1a0aa8cb7e4-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h/chunk-d1a0aa8cb7e4-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h/chunk-d1a0aa8cb7e4-00005-of-00006_research.md` |
| 6 | 1310720-1530016 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h/chunk-d1a0aa8cb7e4-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d1a0aa8cb7e4-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

**Purpose**  
Auto-generated MMIO register-offset header for AMD DCN 3.1.2 display hardware. It exposes register names as preprocessor constants and groups them by hardware `addressBlock` comments, acting as the offset layer between driver register programming code and the underlying display/audio/DMU blocks.

**Important symbols and configuration patterns**  
The file is almost entirely `#define reg... <offset>` plus paired `#define reg..._BASE_IDX <n>`, guarded by `_dcn_3_1_2_OFFSET_HEADER`.  
Visible block families include:

- `AZCONTROLLER*`, `AZENDPOINT*`, `AZINPUTENDPOINT*`, `AZALIA*`, `AZF0*`: HDA/Azalia audio controller, codec root, streams, output/input endpoints.
- `DCCG_*`, `PHYPLL*`, `DP_DTO*`, `DPPCLK*`, `DSCCLK*`, `SYMCLK*`: display clock-generation and DTO programming.
- `DC_PERFMON*`: repeated perfmon register sets for several IP blocks.
- `DMCU_*`, `DMCUB_*`, `DMU_*`: display microcontroller / DMCUB control, memory windows, interrupts, scratch regs, inbox/outbox mailboxes.
- `DWB_*`, `MCIF_WB_*`: display writeback and writeback memory interface.
- `MMHUBBUB_*`, `DCHUBBUB_*`, `DCN_VM_*`: hubbub, VM, watermark, compression, power, timeout, and memory-mapping controls.
- `HUBP0_*`, `HUBPREQ0_*`: one HUBP/HUBPREQ instance’s surface, flip, prefetch, VM, TTU, and viewport programming.
- `VGA_*`, `CRTC8_*`, `SEQ8_*`, `MCIF_*`: VGA legacy path and memory client interface.

Patterns worth noting:

- Multiple symbolic names intentionally alias the same offset, usually for different bitfield interpretations of a shared register. Examples visible here:
  - `regAZCONTROLLER0_GLOBAL_CAPABILITIES`, `MINOR_VERSION`, `MAJOR_VERSION` all map to `0x4b7000`.
  - `CORB_CONTROL`, `CORB_STATUS`, `CORB_SIZE` share one offset.
  - `RIRB_CONTROL`, `RIRB_STATUS`, `RIRB_SIZE` share one offset.
- `BASE_IDX` varies by block (`0`, `1`, `2`, `3`) and is part of the addressing scheme consumer macros/functions will use.
- `addressBlock` comments and `base address` comments are metadata for block origin; the actual usable values in this header are the `reg...` defines.

**Dependencies**  
This chunk has no C functions or structs and only depends on the C preprocessor. In practice it is meant to be consumed by other AMD display driver headers/source that provide:

- register field masks/shifts for the same IP version,
- register access helpers/macros,
- per-block programming sequences.

Those consumers are not shown here, so field semantics cannot be derived from this file alone.

**Integration role**  
This header is part of the hardware-definition layer for DCN 3.1.2. Driver code can stay symbolic (`regDMCUB_INTERRUPT_STATUS`, `regHUBPREQ0_DCSURF_FLIP_CONTROL`, etc.) instead of hardcoding addresses, which is important for:

- ASIC-version-specific register selection,
- low-level firmware/driver interoperability,
- correctness of MMIO programming across many display sub-blocks.

Because it defines hardware-facing offsets, it is effectively part of the driver’s internal hardware ABI.

**Risks**  
- Wrong offsets here would misprogram hardware globally; impact is high despite the file being “just macros.”
- Same-address aliases make misuse easy if code pairs the wrong offset symbol with the wrong field definitions.
- Version coupling is strict: these offsets are for `dcn_3_1_2`; reusing them with another DCN generation would be unsafe.
- The chunk is truncated mid-`HUBPREQ0_VBLANK_PARAMETERS_...`, so this is only a partial view of the file.

**Study notes**  
- Read this file as a register map, not logic.
- The fastest way to study it is by block family: audio/Azalia, clocks/DCCG, microcontrollers/DMU-DMCUB, hubbub/VM, writeback, HUBP/HUBPREQ.
- When tracing real behavior, pair an offset from this file with the corresponding mask/shift header and the block’s programming code in DRM AMD DC.

### Chunk 2: `chunk-d1a0aa8cb7e4-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

This chunk is a generated register-offset map for AMD DCN 3.1.2 display hardware. It contains only preprocessor constants: `reg...` macros give register offsets, `..._BASE_IDX` macros tag the register bank index, and `// addressBlock` comments group registers by hardware IP block and per-instance base address. There is no executable logic here; its purpose is to provide stable symbolic addresses for low-level display driver code.

Important visible symbol families:
- `HUBP*` and `HUBPREQ*`: per-pipe surface, VM, TTU/QoS, blanking, prefetch, flip, and bandwidth/delivery programming. Examples include `regHUBP1_DCSURF_SURFACE_CONFIG`, `regHUBPREQ1_DCN_GLOBAL_TTU_CNTL`, `regHUBPREQ*_VBLANK_PARAMETERS_*`, `regHUBPREQ*_FLIP_PARAMETERS_*`, `regHUBPREQ*_NOM_PARAMETERS_*`.
- `HUBPRET*`: read-line / return-path control and status, e.g. `regHUBPRET1_HUBPRET_READ_LINE_STATUS`.
- `CURSOR0_*`: hardware cursor surface address, position, hotspot, stereo, memory power, and DM data control.
- `DC_PERFMON*`: per-block performance counter and monitor registers such as `PERFCOUNTER_CNTL`, `PERFMON_LOW`, `PERFMON_HI`.
- `DPP_TOP*`, `CNVC_CFG*`, `CNVC_CUR*`, `DSCL*`, `CM*`: display pipe processor programming for format conversion, cursor colorization, scaling, CRC, color space conversion, gamut remap, gamma/blend-gamma, shaper LUTs, and 3D LUT state.
- Repetition is systematic across instances: `0/1/2/3` for HUBP/HUBPREQ/HUBPRET/CURSOR/DC_PERFMON blocks, and `0/1/2` for DPP-side blocks in this chunk.

Dependencies and integration role:
- This header depends on matching driver code elsewhere to actually read/write MMIO registers; by itself it is purely declarative.
- The `addressBlock` and `base address` comments show how instances are laid out (`0x0`, `0x370`, `0x6e0`, `0xa50`, etc.), but the exported macros already encode the final per-instance register offsets.
- In practice this kind of header is typically paired with separate mask/shift headers and register accessor macros, but those files are not visible in this chunk.
- ABI/binary-tooling relevance is high: these constants define the numeric contract between compiled driver code and the hardware register map.

Risks visible from the chunk:
- Instance mix-ups are easy because blocks are nearly identical except for numeric suffixes (`HUBPREQ1_*` vs `HUBPREQ2_*`).
- The simultaneous presence of `addressBlock` base comments and already-offset `reg...` values creates room for accidental double-applying an instance base in consuming code.
- `_BASE_IDX` is uniformly `2` in this chunk; if consuming code interprets that semantically, silent misuse is possible because the meaning is not documented here.
- Because this is generated data, manual edits would be brittle and likely overwritten.
- The chunk is partial: no file header, include guard, provenance comment, or later register ranges are visible.

Study notes:
- Read this file as a hardware taxonomy, not as logic: identify the pipeline stages by prefix (`HUBP` fetch, `HUBPREQ` request scheduling, `CURSOR`, `DPP_TOP`, `CNVC`, `DSCL`, `CM`).
- The repeated per-instance layout is the main pattern worth learning; once one instance is understood, the others are mostly address-offset replicas.
- For reverse-mapping driver behavior, start from a register prefix used by the code under study, then use adjacent macros here to understand the surrounding programming model for that block.

### Chunk 3: `chunk-d1a0aa8cb7e4-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

This chunk is a generated-style AMD DCN 3.1.2 register offset header. It defines preprocessor constants mapping display hardware register names to numeric offsets plus matching `*_BASE_IDX` selector constants. The visible area covers late DPP2 registers, full/large portions of DPP3, MPC/MPCC, MPCC OGAM blocks, output CSC, and RMU color pipeline registers.

Important symbol patterns:

- `regDSCL2_*`, `regDSCL3_*`: scaler/display scaler registers for coefficient RAM, tap control, scale ratios, filter init, overscan, recout, line buffer format/memory, and output buffer memory power.
- `regCM2_*`, `regCM3_*`: color-management registers for post-CSC, gamut remap, gamma correction, blend gamma, shaper LUTs, 3D LUTs, HDR multiplier, coefficient format, dealpha, and memory power state/control.
- `regCNVC_CFG3_*`, `regCNVC_CUR3_*`: DPP3 converter/config and cursor registers, including pixel format, FP scale/bias, color keying, pre-CSC, pre-degamma, pre-dealpha/realpha, and cursor colors.
- `regDPP_TOP2_*`, `regDPP_TOP3_*`: DPP top-level control, soft reset, CRC, and host read controls.
- `regDC_PERFMON13_*`, `regDC_PERFMON14_*`, `regDC_PERFMON15_*`: performance monitor counter/control/state/value registers for DPP2, DPP3, and MPC-related blocks.
- `regMPCC0_*` through `regMPCC3_*`: MPCC composition pipe selectors, OPP routing, blending gains, background color, memory power, status, and update-lock selection.
- `regMPC_*`: global MPC control/reset/CRC, pending status, vupdate lock sets, DWB mux, output mux/denorm/CSC, and RMU controls.
- `regMPCC_OGAM0_*` through visible `regMPCC_OGAM3_*`: per-MPCC output gamma LUT, dual RAM A/B region controls, offsets, gamut remap coefficient format/mode, and matrix coefficients.

The `*_BASE_IDX` values are significant integration metadata. DPP/DPP-top/CNVC/CM/DSCL/perfmon sections shown use base index `2`, while MPC/MPCC/OGAM/RMU/output CSC sections use base index `3`. Driver register access macros likely combine these offsets with base-address tables selected by that index.

Dependencies are purely preprocessor-level: this header exposes constants consumed by AMDGPU DC register tables and accessor macros elsewhere. No functions, types, includes, conditionals, or build rules are visible in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware definition data. Correct numeric offsets are required for MMIO/register programming of display color, scaling, composition, CRC, perf monitoring, power gating, and LUT programming paths. The repeated block structure indicates hardware instances are laid out with regular spacing, but consumers should still use named constants rather than deriving offsets ad hoc.

Risks:

- A wrong offset or base index can program the wrong display register, causing display corruption, hangs, bad color conversion, failed power transitions, or misleading perf/CRC reads.
- The chunk begins and ends mid-file; surrounding include guards, earlier/later register blocks, and the completed final macro are not visible. The last line is truncated at `#defin`, so this chunk alone is not syntactically complete.
- Repeated register families are easy to mis-copy, especially between `CM2`/`CM3`, `RAMA`/`RAMB`, and `OGAM0`-`OGAM3`.
- Address comments and offsets must stay synchronized; visible comments show different hardware base addresses while offsets remain compact register indices.

Study notes:

- Treat this as generated hardware interface data, not handwritten logic.
- Study by block: DPP pipeline input/conversion/scaling/color management first, then MPC composition/output/RMU.
- Watch the naming hierarchy: `reg<block instance>_<register>` plus `*_BASE_IDX`.
- `RAMA`/`RAMB` pairs indicate double-buffered LUT/curve state.
- Matrix-style registers such as `C11_C12`, `C13_C14`, etc. encode color-space transform coefficients.

### Chunk 4: `chunk-d1a0aa8cb7e4-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

This chunk is a generated-style AMD DCN 3.1.2 hardware register offset header. It contains only preprocessor constants: `reg...` macros for MMIO register offsets and paired `reg..._BASE_IDX` macros that select a register base table index. There are no functions, structs, includes, or executable logic visible.

Important register groups visible here:

- `MPC_RMU1_*`: shaper LUT, RAM A/B region controls, 3D LUT mode/index/data/read-write controls, and output normalization/offset registers. These are color pipeline/register programming symbols.
- `ABM0` through `ABM3`: ambient/backlight modulation and PWM-related registers, including user/current/target ABM levels, duty cycle, ACE thresholds/slopes, luma statistics, histogram results, sample rates, and lock controls. These use `_BASE_IDX 3`.
- `DPG0` through `DPG3`, `FMT0` through `FMT3`, `OPPBUF0` through `OPPBUF3`, `OPP_PIPE*`, and `OPP_PIPE_CRC*`: output pixel processor pattern generation, formatter, buffering, pipe control, and CRC register offsets. These use `_BASE_IDX 2`.
- `DSCRM0` through `DSCRM2`: DSC forward config offsets.
- `OPP_TOP_*` and `DC_PERFMON16_*`: OPP clock/ABM top-level control and performance counter registers.
- `ODM0` through `ODM3`: OPTC input/global/data format/width/memory configuration registers.
- `OTG0` through `OTG3`: timing generator registers for horizontal/vertical totals, sync, triggers, status, counters, CRC windows/data, interrupts, update locks, dynamic refresh rate, global sync, DSC start, and spare registers.
- `HPD0` through `HPD4`: hot-plug detect interrupt/control/filter registers.
- `DP0` and `DP1`: DisplayPort link, MSA, DPHY, secondary packet/audio, MST/MSE, DSC, ALPM, and GSP register offsets.
- `DIG0` and partial `DIG1`: digital frontend/backend, HDMI metadata/audio/infoframe/generic packet, TMDS, CRC, and related control registers. The chunk ends mid-definition at `regDIG1_TMDS_CTL2_3_GEN_CNTL`.

Integration role: this header is a hardware ABI map used by AMDGPU display code to translate symbolic register names into ASIC-specific offsets. The `_BASE_IDX` values likely drive common register access helpers that combine a base-address table entry with the offset macro.

Risks and cautions:

- These constants are hardware-contract data; incorrect offsets or base indices can program the wrong MMIO register.
- The file appears generated or table-derived, so manual edits are risky unless synchronized with the source register database.
- Repeated per-instance blocks make copy/paste errors hard to spot; instance stride patterns should be validated against the authoritative register spec.
- The visible chunk is partial: it starts after a truncated previous macro and ends inside `DIG1`, so completeness cannot be assessed from this view alone.

Study notes: read this as a symbolic register map, not business logic. The most useful way to navigate it is by display pipeline stage: color/MPC, backlight/ABM, output formatting/OPP, timing/OTG, connector hotplug/HPD, and link encoder DP/DIG.

### Chunk 5: `chunk-d1a0aa8cb7e4-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

Partial auto-generated register-offset header for AMD DCN 3.1.2 display hardware. This chunk is pure data: `#define` MMIO offsets plus `*_BASE_IDX` tags, grouped by `addressBlock` comments and base addresses. There is no executable logic here; its purpose is to give the DRM AMD display code stable symbolic names for hardware register programming.

Important symbol groups visible in this chunk:
- `regDP2_*`, `regDP3_*`, `regDP4_*`: DisplayPort stream/link blocks. Registers cover link control, pixel format, MSA timing/colorimetry, DPHY training/scrambling/CRC, secondary packet framing/audio timestamps, MSE, DSC enablement, ALPM, and GSP packet controls.
- `regDIG2_*`, `regDIG3_*`, `regDIG4_*`: digital encoder blocks for HDMI/TMDS/DIG frontend/backend control, test/clock patterns, ACR/audio packetization, infoframes, generic packets, TMDS control characters, and force-disable/version registers.
- `regAFMT0_*` through `regAFMT4_*`: audio formatter blocks for HDMI/DP audio packets, IEC 60958 payload words, CRC, audio source control, and memory power.
- `regDME*_*` and `regVPG*_*`: metadata / packet-generation plumbing. `VPG` exposes generic packet and ISRC/MPEG info access; `DME` is minimal here with control and memory-control only.
- `regDP_AUX0_*` through `regDP_AUX4_*`: AUX channel engines for DP sideband traffic, including SW/LS status/data, arbitration, interrupts, DPHY TX/RX control, GTC sync, and PHY wake.
- `regDC_I2C_*`, `regDIO_*`, `regDCIO_*`, `regDC_GPIO_*`: shared display I/O plumbing for DDC/I2C, link routing, scratch/debug, clocks/power, GPIO/pad control, HPD/DDC/AUX pads, and global link/channel crossbar selection.
- `regDCIO_UNIPHY{1..4}_UNIPHY_MACRO_CNTL_RESERVED*`: large reserved register ranges for PHY macro control. The symbolic names preserve addressability but provide no semantic decoding in this file.
- `regPWRSEQ0_*`, `regPWRSEQ1_*`: panel power sequencing and backlight PWM control/state/delay registers.
- `regDSC_TOP*_*`, `regDSCCIF*_*`, `regDSCC*_*`, `regDC_PERFMON1{9,20}_*`: Display Stream Compression top/interface/core and related perfmon counters, including PPS config words, error metrics, rate-buffer fullness, and memory power.

Dependencies and integration role:
- This header depends on companion mask/shift/register-field headers elsewhere in the ASIC register tree; offsets alone are not enough to program bitfields safely.
- It is intended for low-level AMD display code that builds per-instance register maps and issues MMIO reads/writes through common register access macros.
- The repeated naming/offset structure suggests code generation from hardware IP descriptions; driver code can exploit that regularity when instantiating DP/DIG/AFMT/VPG/AUX blocks.

Risks:
- Instance confusion is easy: many blocks differ only by prefix (`DP2` vs `DP3`, `DIG3` vs `DIG4`) while register names are otherwise identical.
- `*_BASE_IDX` is uniformly `2` in this chunk; consumers must know what that index means externally, because this file does not explain it.
- Reserved `UNIPHY_MACRO_CNTL_RESERVED*` names expose addresses without semantics, so writes there are especially hazardous unless another source documents them.
- This is only a partial view; earlier/later chunks likely contain related instances (`DP0/1`, `DIG0/1`, more DSC blocks), so conclusions about full block coverage should be avoided.

Study notes:
- Naming pattern is consistent: `reg<INSTANCE>_<REGISTER>` plus `<REGISTER>_BASE_IDX`.
- AddressBlock comments are the best guide to hardware submodule boundaries.
- Cross-instance offsets are highly regular, which is useful when tracing how one logical encoder pipeline is replicated across multiple links.
- The DSC sections are the densest semantically: `DSC_TOP` is top-level control, `DSCCIF` is interface glue, and `DSCC` holds compression/PPS/error/rate-control state.

### Chunk 6: `chunk-d1a0aa8cb7e4-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

This chunk is the tail of a generated AMD DCN 3.1.2 ASIC register-offset header. It contains only preprocessor constants: `reg*` MMIO register offsets, matching `*_BASE_IDX` selector constants, and `ix*` indexed-register offsets. There are no functions, structs, includes, or executable logic visible. The final `#endif` is present, but the opening guard is outside this chunk.

Important symbol groups visible:

- DSC/DC performance blocks: `regDSCC2_*`, `regDSCCIF2_*`, `regDSC_TOP2_*`, `regDC_PERFMON21_*`, `regDC_PERFMON22_*`.
- HPO top and stream mapper: `regHPO_TOP_*`, `regDP_STREAM_MAPPER_CONTROL0..3`.
- HPO HDMI stream encoder audio/packet blocks: `regAFMT5_*`, `regDME5_*`, `regVPG5_*`.
- HPO DisplayPort stream encoders 0-3: `regDP_STREAM_ENC{0..3}_*`, `regAPG{0..3}_*`, `regDME{6..9}_*`, `regVPG{6..9}_*`.
- DP 32-symbol stream encoders 0-3: large repeated sets under `regDP_SYM32_ENC{0..3}_*`, covering MSA, pixel format, SDP/GSP controls, audio SDP, metadata packets, VBID, stream control, panel replay, CRC, memory power, and spare registers.
- DP link/PHY blocks: `regDP_LINK_ENC0_*`, `regDP_LINK_ENC1_*`, `regDP_DPHY_SYM320_*`, `regDP_DPHY_SYM321_*`.
- DCHVM block: `regDCHVM_*` for control, clock, memory, RIOMMU control/status.
- Legacy/indexed VGA blocks: `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`.
- Azalia/HD-audio indexed blocks: `ixAZALIA_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, stream latency/fifo counters `ixAZF0STREAM{0..15}_*`, output endpoints `ixAZF0ENDPOINT{0..7}_*`, and input endpoints `ixAZF0INPUTENDPOINT{0..7}_*`.

Dependencies are implicit preprocessor dependencies only: consumers include this header to resolve symbolic register names to numeric offsets. The visible constants are hardware ABI-facing; changing a value or base index changes which register a driver reads/writes. The `*_BASE_IDX` values are mostly `2` for DC/display blocks and `3` for some HPO/AFMT/VPG blocks, so register-access helpers must preserve both the offset and base-index pairing.

Integration role: this file is a register map layer for AMDGPU display code. Higher-level driver code can use named symbols instead of hard-coded addresses for display compression, HPO DP/HDMI output, audio packet generation, DisplayPort PHY/link test/status, virtual memory control, VGA indexed registers, and Azalia audio endpoint state.

Risks and maintenance notes:

- This is generated-style data; manual edits are high risk because numeric constants are dense, repetitive, and hardware-specific.
- Repeated endpoint blocks are structurally similar but not safely interchangeable by text alone; endpoint number is embedded in the macro name while many offsets repeat.
- Some aliases are visible, e.g. `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR_DATA` both map to `0x3776`; this may be intentional aliasing and should not be “deduplicated” casually.
- The chunk begins mid-file with a stray visible `2`, so earlier context may include the start of a macro or previous definition; do not analyze header-level structure from this chunk alone.
- Study this as a hardware register namespace: learn the prefix conventions first (`reg` direct MMIO, `ix` indexed register, `_BASE_IDX` base selector), then compare repeated encoder/endpoint blocks for instance numbering and offset spacing.
