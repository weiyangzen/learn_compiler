# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Chunk count: 7

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h/chunk-bfd00d881421-00001-of-00007_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h/chunk-bfd00d881421-00002-of-00007_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h/chunk-bfd00d881421-00003-of-00007_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h/chunk-bfd00d881421-00004-of-00007_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h/chunk-bfd00d881421-00005-of-00007_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h/chunk-bfd00d881421-00006-of-00007_research.md` |
| 7 | 1572864-1782949 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h/chunk-bfd00d881421-00007-of-00007_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bfd00d881421-00001-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This is a generated-style AMD DCN 4.2.0 register offset header. It provides preprocessor constants mapping hardware register names to numeric offsets or indirect-index values for display/audio blocks. The visible chunk contains no functions or types, only `#define` constants guarded by `_dcn_4_2_0_OFFSET_HEADER`.

Important symbol patterns:
- `reg...` constants describe direct MMIO-style register offsets, usually paired with `reg..._BASE_IDX`.
- `ix...` constants describe indirect register indices/debug selectors.
- `*_BASE_IDX` values are significant routing metadata. Visible values include `0`, `1`, and `2`; several registers reuse the same offset with different base indices or alias names.
- Address blocks are grouped by comments, e.g. `dce_dc_hda_azcontroller_azdec`, `dc_perfmon_dc_perfmondebugind`, `dce_dc_dccg_dccg_dispdec`, and many DP/DIG/AUX/Azalia/DSC/DPIA debug blocks.

Major visible hardware areas:
- Azalia/HDA controller, streams, endpoints, codec verb/index spaces, CRC/status, sink/audio descriptors.
- DisplayPort debug, FE, refclk, AUX, link encoder, DPHY/SYM32, stream encoder, DPIA port/ML/AUX debug.
- DIG, HDMI stream/link/FRL encoder debug.
- DCCG clocking and DTO control registers, including pixel-rate, display/audio clocks, gate-disable controls, soft reset, vsync latch/counter registers.
- Perfmon, MCIF writeback, hubbub, ODM, RBBMIF, IHC, DMU, DCPG, DSC/DSCC debug blocks.

Dependencies are implicit: this header is meant to be included by AMDGPU/DC display code and companion register mask/shift headers. It has no local includes and depends on consumers interpreting the macro naming convention correctly. The constants likely feed register access macros elsewhere that combine offset plus base index to read/write the correct hardware instance.

Integration role is ABI/binary-tooling-relevant because these values are hardware contract data. A wrong offset, alias, or base index can make the driver touch the wrong display/audio register. Repeated endpoint and stream blocks are intentionally patterned, so consumers may build tables from these names or include them in ASIC-specific register lists.

Risks and study notes:
- Treat this as generated hardware metadata; manual edits are high risk.
- Duplicate numeric offsets are not necessarily bugs: examples include FIFO size/format sharing offsets and alias registers with different names.
- `BASE_IDX` must be preserved with the offset; using only the hex value can select the wrong register aperture.
- The chunk is partial: it starts at file byte 0 and ends mid `azinputendpoint_f2codecind` definitions, so the final include guard closure and later register blocks are not visible here.
- For studying usage, search consumers by macro prefix such as `regDCCG_`, `regAZSTREAM`, `ixAZALIA_F2_`, or `ixDP_LINK_ENC0_` rather than by this whole generated filename.

### Chunk 2: `chunk-bfd00d881421-00002-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This chunk is a generated-style AMD DCN 4.2.0 register offset header. It defines preprocessor constants mapping symbolic register names to MMIO/register indices, plus paired `_BASE_IDX` constants, almost uniformly `2`, for AMD display driver register access macros.

Important visible symbol groups:

- `ixAZALIA_*`: indexed Azalia/HD-audio codec input pin controls and parameters near `0x777a`-`0x7f0c`.
- `regDC_PERFMON[0-7]_*`: repeated display performance counter blocks with control, state, current value, high/low counter registers.
- `regDOMAIN*_PG_*`, `regDCPG_*`, `regDC_IP_REQUEST_CNTL`: display power-gating domain configuration/status and interrupt controls.
- `regDMCUB_*`: large DMCUB microcontroller register area, including region offsets/top addresses, interrupt/status/ack registers, inbox/outbox rings, scratch registers, GPINT data, timer, fault addresses, memory/security controls, and register mailbox messages.
- `regMCIF_WB_*`, `regMMHUBBUB_*`: writeback buffer manager, MMHUBBUB warmup, watermark, clock/reset, VMID/security, memory power, and status controls.
- `regAZ*`, `regAZALIA_*`, `regAZF0STREAM*`, `regAZF0ENDPOINT*`, `regAZF0INPUTENDPOINT*`: display audio stream/controller/codec endpoint register offsets.
- `regDCHUBBUB_*`, `regDCN_VM_*`: hubbub memory arbitration, VM aperture/location, security levels, fault handling, page-table contexts `0..15`, CRC/debug, watermark and p-state controls.
- `regHUBP[0-2]_*`, `regHUBPREQ[0-2]_*`, `regHUBPRET[0-1]_*`, `regCURSOR0_[0-1]_*`: per-pipe HUBP/HUBPREQ/HUBPRET/cursor register maps for display surfaces, viewports, surface addresses, flips, TTU/QoS, VM, prefetch, timing parameters, cursor metadata, and per-pipe debug/power controls.

The file has no executable logic in this chunk. Its dependency surface is the C preprocessor: downstream AMDGPU/DC code includes it to bind register-access helper macros or register tables to ASIC-specific numeric offsets. The visible comments preserve address block names and base addresses, which are useful for correlating symbols to hardware blocks, but the actual consumed API is the `#define` namespace.

Integration role: this header is ABI/binary-tooling-relevant because these constants determine which hardware registers the kernel driver reads or writes for DCN 4.2.0 display, audio, memory hub, VM, power, interrupt, and microcontroller operations. A wrong value can silently target the wrong register.

Risks and maintenance notes:

- The chunk begins and ends mid-file, so include guards, license, earlier/later blocks, and any generated provenance are not visible.
- Constants are dense and repetitive; manual edits are high risk. Changes should come from the same register-generation source used for the surrounding AMD ASIC headers.
- `_BASE_IDX` consistency matters for indirect/register-base access helpers. Most visible definitions use `_BASE_IDX 2`; a stray different value would be significant.
- Repeated per-instance blocks show predictable offset spacing, for example HUBP/HUBPREQ instances `0`, `1`, and `2`; validation should compare generated deltas rather than spot-check isolated lines.
- Register gaps are intentional-looking in several blocks, so missing numeric continuity alone is not evidence of an error.

Study notes: read this as a hardware map, not a driver algorithm. The most useful way to navigate it is by prefix: `DMCUB` for display microcontroller messaging/faults, `DCHUBBUB`/`HUBP`/`HUBPREQ` for display memory fetch and timing, `DCN_VM` for display VM contexts, `AZALIA`/`AZF0*` for display audio, and `DC_PERFMON*` for instrumentation.

### Chunk 3: `chunk-bfd00d881421-00003-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This chunk is a generated-style AMD DCN 4.2.0 register-offset header. It defines C preprocessor macros mapping display hardware register names to numeric offsets, plus paired `_BASE_IDX` macros. The visible region covers parts of HUBP/HUBPREQ/HUBPRET/CURSOR blocks and DPP pipeline instances 0 through part of 3.

Important symbol families:

- `regHUBPREQ2_*`, `regHUBPRET2_*`, `regCURSOR0_2_*`, `regDC_PERFMON8_*`: tail of HUBP instance 2 request/return/cursor/perfmon register offsets.
- `regHUBP3_*`, `regHUBPREQ3_*`, `regHUBPRET3_*`, `regCURSOR0_3_*`, `regDC_PERFMON9_*`: HUBP instance 3 surface, VM, flip, timing, cursor, memory power, and perfmon offsets.
- `regDPP_TOP{0,1,2,3}_*`: DPP control, soft reset, CRC, and host-read control registers.
- `regCNVC_CFG{0,1,2,3}_*`: converter configuration, pixel format, fixed-point bias/scale, color keying, pre-CSC matrices, coefficient format, degamma/realpha.
- `regCM_CUR{0,1,2,3}_*`: cursor color/matrix controls inside color-management cursor blocks.
- `regDSCL{0,1,2,3}_*`: scaler/filter/tap control, viewport/output sizing, line buffer, memory power, EASF, sharpening, and LUT-related offsets.
- `regCM{0,1,2,3}_*`: color-management control, post-CSC matrices, gamma correction LUT/RAM A/RAM B region controls, HDR multiplier, histogram, debug, and memory power offsets.
- `regDC_PERFMON10_*` through `regDC_PERFMON12_*`: DPP perfmon counter registers for DPP instances 0-2.

Every visible register has a paired `_BASE_IDX` set to `2`. The comments provide address-block names and base addresses, but the macro values themselves are compact register indices such as `0x0879`, `0x0d69`, or `0x1106`.

Dependencies are purely preprocessor-level: this header exposes constants for other AMDGPU/DC display code to include when building register tables or issuing MMIO register accesses. No functions, types, includes, conditionals, or executable logic are visible in this chunk.

Integration role: this file is ABI/binary-tooling relevant because these numeric offsets bind driver source code to hardware register layout. Higher-level register access macros likely combine these `reg*` constants with field masks/shifts from companion headers, but those companions are not visible here.

Risks and gotchas:

- The chunk begins and ends mid-file, so surrounding include guards, licensing, generation metadata, and remaining definitions are unavailable.
- Any wrong offset or `_BASE_IDX` silently targets the wrong hardware register.
- Many blocks are repeated per instance with regular naming; copy/paste or generator drift could affect only one instance.
- Sparse gaps in offset sequences are visible and should not be “filled in” manually without the hardware source data.
- Names encode hardware block topology; renaming can break downstream macro composition even if numeric values stay unchanged.

Study notes: read this as a hardware register map, not hand-written application logic. Track patterns by instance number: HUBP/HUBPREQ instance 3, DPP pipeline instances 0-3, and perfmon instances 8-12. For any behavioral understanding, pair these offsets with the corresponding mask/shift headers and the driver code that writes registers.

### Chunk 4: `chunk-bfd00d881421-00004-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This chunk is a generated-style AMD DCN 4.2.0 register-offset header. It contains only preprocessor constants: `reg...` symbols map hardware register names to hex offsets, and each has a paired `..._BASE_IDX`, consistently `2` in this view.

Important visible register groups include:

- Color management/gamma correction for `CM3`, especially `CM_GAMCOR_RAMA/RAMB_*`, histogram registers, memory power, debug, and coefficient/dealpha controls.
- DisplayPort AUX blocks `DP_AUX0` through `DP_AUX4`, each with AUX control/status/data, DPHY TX/RX control/status, and PHY wake registers.
- Hot-plug detect blocks `HPD0` through `HPD4`.
- DPIA and PHY mux controls, including `DPIA_MUX0..5` and `PHY_MUX0..4`.
- Output pixel processor blocks: `FMT0..3`, `DPG0..3`, `OPPBUF0..3`, `OPP_PIPE0..3`, and OPP pipe CRC registers.
- ODM/OPTC timing blocks: `ODM0..3`, `OTG0..3`, plus `OPTC_MISC`.
- DIO/I2C/DDC and stream mapping registers.
- DIG/VPG/APG/DME/DP output path registers, including HDMI, TMDS, DisplayPort main-link, secondary-data, audio, ALPM, MST/MSE, and CRC/status controls.

Dependencies are minimal in this chunk: it exposes C preprocessor names and constants, with no functions, structs, includes, or conditional compilation visible. Its integration role is as an ABI/MMIO register map for AMD display driver code; consumers can use these symbolic offsets instead of hard-coded addresses when programming DCN display hardware.

Risks are mostly correctness and maintenance risks. A wrong hex value or `BASE_IDX` can direct MMIO reads/writes to the wrong hardware register. The repeated instance patterns make copy/paste or generator mistakes hard to spot. Some spellings, such as `DRR_CONTOL2`, appear intentionally preserved in symbol names and should not be “fixed” casually unless all consumers and generated sources agree. The chunk starts and ends mid-file, so surrounding guards, includes, licensing, and trailing definitions are not visible.

Study notes: treat this as data, not behavior. The useful structure is the address-block grouping and repeated per-instance naming convention: `regOTG0_*`, `regOTG1_*`, etc. For compiler or tooling study, this is a good example of large generated macro tables where symbol stability matters more than local readability.

### Chunk 5: `chunk-bfd00d881421-00005-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This chunk is a register-offset map for the DCN 4.2.0 display pipeline. It contains only `#define` constants: symbolic register names, numeric offsets, and a matching `*_BASE_IDX` value, grouped by `addressBlock` comments that identify the hardware block and its nominal base address.

- Purpose: provide compile-time MMIO register identifiers for AMD display IP blocks so driver code can name registers symbolically instead of hardcoding offsets.
- Visible organization: the chunk is instance-heavy and mostly covers display-output and compression blocks:
  - `DIG1` to `DIG4`: front-end/back-end digital encoder, HDMI, TMDS, CRC, FIFO, and audio control registers such as `regDIG1_DIG_FE_CNTL`, `regDIG2_HDMI_CONTROL`, `regDIG4_TMDS_CNTL`.
  - `DP1` to `DP4`: classic DP encoder/link registers for stream config, MSA/VBID, training, CRC, TU, MSE, ALPM, symbol counters, and panel replay, e.g. `regDP1_DP_LINK_CNTL`, `regDP3_DP_DPHY_FAST_TRAINING_STATUS`.
  - `VPG2` to `VPG5`, `APG2` to `APG5`, `DME2` to `DME5`: sideband packet, audio packet, and memory/control sub-blocks attached to display encoders.
  - `DSC_TOP0` to `DSC_TOP3`, `DSCCIF0` to `DSCCIF3`, `DSCC0` to `DSCC3`: Display Stream Compression top/config/PPS/error/debug registers.
  - `DC_PERFMON17` to `DC_PERFMON21`: perf counters attached to DSC and writeback areas.
  - `DWB*`: display writeback, flow control, CRC, gamut remap, and output gamma (`OGAM`) programming.
  - `DCHVM*`: HVM / RIOMMU-related display virtualization control.
  - HPO DP blocks: `DP_STREAM_ENC0_*`, `DP_SYM32_ENC0_*`, `DP_LINK_ENC0_*`, `DP_DPHY_SYM320_*`, showing newer high-performance DP stream/link/symbol encoder programming.
- Important configuration pattern: nearly every symbol has `*_BASE_IDX 2`. That suggests downstream accessor macros treat these offsets as belonging to a common register-base table entry rather than using raw absolute addresses alone.
- Dependencies: this header depends on consumers elsewhere in the driver that know how to turn names like `regDP2_DP_TU_CNTL` into actual MMIO accesses. In practice it pairs with bitfield-mask/shift headers and register access helpers; this file alone gives offsets, not field layouts or semantics.
- Integration role: it is ABI/binary-tooling relevant because these numeric offsets are the contract between the driver and the display hardware. Any mismatch here would program the wrong register bank.
- Risks:
  - The file is highly repetitive across instances, so copy/paste or generation errors are hard to spot by eye.
  - Similar names across `DIGn`/`DPn`/`DSCCn` make instance mixups easy during driver development.
  - This chunk is partial and ends mid-definition at `regDP_DPHY_SYM320_DP_DPHY_SYM32_ALPM_CONTROL_BA...`, so the final block is incomplete in the provided view.
  - Some sub-blocks are asymmetric in visible coverage, for example `APG4` shows fewer registers than `APG2`/`APG3`; that may be intentional hardware layout, but this chunk alone cannot explain why.
- Study notes:
  - Read by `addressBlock` first; each comment is the real hardware grouping.
  - Then track repeated instance templates: `DIG1` to `DIG4`, `DP1` to `DP4`, `DSCC0` to `DSCC3`.
  - For bring-up/debug work, the highest-signal families in this chunk are DP link/training registers, DSC PPS/config/status registers, and DWB output/color-path registers.
  - Numeric offsets appear monotonically grouped, which is useful for sanity-checking generated tables and spotting missing instance ranges.

### Chunk 6: `chunk-bfd00d881421-00006-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This chunk is a generated-style AMDGPU DCN 4.2.0 register-offset header. It defines preprocessor macros mapping display hardware register names to numeric offsets, plus companion `_BASE_IDX` macros that identify the register base/index space. The visible portion is entirely `#define` data and `// addressBlock` comments; there are no functions, structs, enums, or executable logic.

Important symbols are grouped by hardware address blocks. The first major set covers HPO DisplayPort stream/link/PHY blocks for stream encoders 1 through 3: `regDP_STREAM_ENC*`, `regAPG6/7/8`, `regDME6/7/8`, `regVPG6/7/8`, `regDP_SYM32_ENC*`, `regDP_LINK_ENC*`, and `regDP_DPHY_SYM32*`. These include clock/input/audio control, generic packet handling, SDP/GSP controls, video MSA/pixel-format/VBID/CRC controls, ALPM sleep/wake controls, symbol counters, PRBS/test-pattern seeds, eDP ASSR/configuration, and error/status registers. These entries consistently use `_BASE_IDX 2`.

The later visible region switches to MPC/color pipeline blocks using `_BASE_IDX 3`: `regMPCC0` through `regMPCC3`, `regMPCC_OGAM0` through `regMPCC_OGAM3`, `regMPC_OUT*`, `regMPC_RMCM0/1`, `regDC_PERFMON22`, and the beginning of `regMPCC_MCM0`. These cover MPCC plane composition selection/control/status, output gamma LUTs and region tables, gamut remap coefficients, output CSC/denorm controls, RMCM shaper LUTs, 3D LUT controls, memory power controls, fast-load status, debug index/data registers, and performance counter registers.

Dependencies are implicit C preprocessor consumers elsewhere in the AMD display driver. Code using register access helpers can include this header and refer to symbolic names instead of hard-coded offsets. The companion `_BASE_IDX` values are ABI/binary-tooling-relevant because they select the correct MMIO/register aperture or generated register namespace; using the right offset with the wrong base index would target a different hardware block.

Integration role: this file is part of the ASIC register database for DCN 4.2.0. It bridges generated hardware register maps and driver implementation code that programs display pipelines, DisplayPort stream/link encoders, color management, LUT loading, CSC/gamut transforms, ALPM behavior, CRC/symbol counters, and perfmon/debug paths.

Risks: the file is highly mechanical and repetitive, so copy/paste or generation errors are hard to detect by inspection. Offsets are not validated in this chunk, and the chunk begins and ends mid-file, including a truncated final macro line, so completeness cannot be assessed here. The repeated instance patterns make off-by-instance mistakes plausible, especially where encoder/APG/DME/VPG numbering differs from stream numbering. Any manual edit to these constants could break low-level hardware programming.

Study notes: read this as a register map, not normal C logic. Track three things together: address block comment, register macro prefix, and `_BASE_IDX`. The visible DP HPO blocks progress in repeated per-stream groups, while the MPC blocks progress through composition, output gamma/color transforms, RMCM/MCM LUTs, and perf/debug registers. For behavior, this header alone only names addresses; field meanings and call sites must come from other headers or driver code not included in the prompt.

### Chunk 7: `chunk-bfd00d881421-00007-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This chunk is a hardware register-offset header for AMD DCN 4.2.0 display hardware. It contains only preprocessor constants: `reg...` names mapped to numeric register offsets, plus matching `..._BASE_IDX` constants, almost all set to `3`.

Important symbol groups visible:

- `regMPCC_MCM{1,2,3}_...`: per-MPCC color-management blocks, including shaper LUTs, 3D LUTs, 1D LUT RAM A/B controls, gamut remap coefficient registers, memory power control, and fast-load status/select.
- `regMPC_...`: MPC global control/status registers such as clock control, soft reset, CRC, pending status, vupdate lock sets, HUBP 3D LUT fast-load config, and DWB mux.
- `regHDMI_*`, `regAPG9_*`, `regVPG9_*`, `regDME9_*`, `regHPO_*`, `regDP_STREAM_MAPPER_*`: HPO HDMI/DP output path registers for stream encoding, transport block encoding, packet generation, FRL, link encoding, top-level control, and perf monitoring.
- `regABM{0,1,2,3}_...`: adaptive backlight management and PWM/luma/histogram control registers, repeated per instance.
- `regDPIA_*`: DPIA microcontroller/glue/perf/interrupt/timeout/status registers.
- `regAZ*`: HD Audio controller, endpoint, root, and stream descriptor registers. Several logical register names intentionally share the same address, reflecting subfields or aliases within the same hardware register.

Dependencies are implicit: other AMDGPU/DCN code will include this header and pair these offsets with field-mask/shift headers or register-access macros. This file itself has no functions, types, or includes visible in the chunk.

Integration role: this is ABI/binary-tooling-relevant hardware description data. Driver code depends on exact numeric offsets to perform MMIO/register access against DCN 4.2.0 ASICs. The repeated instance patterns let generic display code address similar blocks across MPCC MCM, ABM, AZ stream, and HUBP instances.

Risks:

- Offsets are magic hardware contract values; a wrong constant can program the wrong register.
- Duplicate numeric addresses are present and likely deliberate for packed registers or aliases, so deduplication would be unsafe.
- The chunk begins mid-definition and ends at `#endif`; header guard and earlier register ranges are not visible.
- The dense generated style makes manual edits risky. Changes should come from the same register-generation source used for the rest of AMD ASIC headers.

Study notes: read names structurally: `reg<block><instance>_<register>` plus `BASE_IDX`. Instance spacing is visible, for example MPCC MCM blocks progress through contiguous offset ranges, and AZ stream descriptors repeat every stream. Treat this file as data, not logic; behavior lives in the code that consumes these constants.
