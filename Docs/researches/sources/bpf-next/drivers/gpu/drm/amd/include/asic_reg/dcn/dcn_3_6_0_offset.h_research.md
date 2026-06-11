# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h/chunk-fda4f2398cea-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h/chunk-fda4f2398cea-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h/chunk-fda4f2398cea-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h/chunk-fda4f2398cea-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h/chunk-fda4f2398cea-00005-of-00006_research.md` |
| 6 | 1310720-1568700 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h/chunk-fda4f2398cea-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-fda4f2398cea-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

**Purpose:** This is an AMDGPU DCN 3.6.0 ASIC register offset header. It maps hardware register symbolic names to numeric register offsets and companion `_BASE_IDX` values used by AMD display driver register access macros.

**Important symbols/configuration:** The file is entirely preprocessor definitions guarded by `_dcn_3_6_0_OFFSET_HEADER`. Visible register groups include HDA/Azalia audio controller and endpoints, DCCG display clock generator, DMU/DMCUB control and mailbox registers, display writeback (`DWB`, `MCIF_WB`), MMHUBBUB/DCHUBBUB memory and arbitration registers, VM context/page-table registers, HUBP/HUBPREQ/HUBPRET surface fetch registers, cursor registers, and repeated `DC_PERFMONn_*` blocks. Each register has a `regNAME` offset and `regNAME_BASE_IDX`, commonly `2`, with some HDA and DCCG entries using `0`, `1`, or `3`.

**Dependencies:** No includes or executable code are visible. The dependency is structural: other AMDGPU DC/DCN source files include this header and pair these offsets with matching mask/shift headers and register access helpers. Correctness depends on the hardware register database that generated these constants.

**Integration role:** This header is ABI/binary-tooling relevant because these constants define the exact MMIO/register-address interface the driver uses for DCN 3.6.0 hardware. Higher-level driver code should refer to symbolic names such as `regDMCUB_CNTL`, `regDCHUBBUB_ARB_*`, or `regHUBP0_DCSURF_*` instead of hard-coded offsets.

**Risks:** The main risk is silent hardware misprogramming if an offset or base index is wrong, copied from the wrong ASIC generation, or paired with mismatched masks/shifts. Some aliases intentionally share offsets, for example multiple Azalia command/data/index definitions at the same address, so duplicate values are not necessarily errors. The chunk ends mid-definition at `regHUBP1_HUBP_MEASURE_WIN_CTRL_DCFCLK`, so this is only a partial view.

**Study notes:** Read this as generated register metadata, not hand-written logic. Useful patterns are the address-block comments, repeated per-instance layouts (`HUBP0`, `HUBP1`, streams/endpoints, perfmon blocks), and the distinction between the register offset and `_BASE_IDX`. For debugging display bring-up, DMCUB, clocking, VM faults, audio, writeback, and hub arbitration, these symbols provide the source names needed to trace register reads/writes in AMDGPU DCN code.

### Chunk 2: `chunk-fda4f2398cea-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

Partial generated-style AMD DCN 3.6 register offset header. This chunk defines preprocessor constants mapping display hardware register names to numeric offsets, plus paired `_BASE_IDX` constants, almost always `2`. It contains no executable logic, types, functions, or includes in the visible portion.

Important symbols are grouped by `addressBlock` comments. The visible chunk covers HUBP/HUBPREQ/HUBPRET/CURSOR/DC_PERFMON blocks for instances 1-3, then DPP pipeline blocks for instances 0-3. Register groups include surface address/pitch/control and flip registers, VM/TLB/aperture registers, TTU/QoS timing controls, cursor surface and DMDATA registers, perf monitor counters, CNVC color conversion registers, DSCL scaler registers, CM color management/gamma/CSC registers, and DPP top control/reset/CRC host-read registers.

The naming pattern is the key integration contract: consumers can select per-instance registers by macro name such as `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS` or `regCM3_CM_GAMCOR_LUT_DATA`. The paired `*_BASE_IDX` macros likely feed register-access helpers that need both an offset and a base-address table index. Address block comments expose hardware block base addresses, but the actual macro values are offset constants like `0x07c2`, not the comment base values.

Dependencies are implicit: this header is meant to be included by AMDGPU DC/DCN driver code and register-list macros, especially code that programs display pipes, cursor planes, memory fetch, scaling, color conversion, gamma correction, CRC, and performance counters. No visible dependency declarations exist in this chunk.

Risks are mostly data integrity risks. A wrong offset or instance suffix would compile cleanly but program the wrong hardware register. The repeated blocks are highly regular but not perfectly contiguous, so manual edits are risky. The visible chunk also begins and ends mid-file, so any include guards, generation metadata, or trailing macro completeness cannot be assessed here.

Study notes: treat this as hardware ABI data, not ordinary hand-written C. Compare instance blocks by pattern when debugging: HUBPREQ1/2/3 and CM0/1/2/3 repeat the same functional register set with shifted offsets. For field meanings, this file is insufficient; pair these offsets with corresponding mask/shift headers and the driver code that uses the `reg*` names.

### Chunk 3: `chunk-fda4f2398cea-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

This chunk is a generated-style AMD DCN 3.6 register-offset header. It contains only C preprocessor `#define` constants mapping display hardware register names to numeric offsets plus paired `_BASE_IDX` selector values. There is no executable logic, type definition, include, or local validation visible in this partial view.

Important visible register groups:

- `regMPCC0_*` through `regMPCC3_*`: MPC compositor channel controls for top/bottom source selection, OPP binding, gains, background color, memory power, and status. Visible offsets are instance-strided: `0x0000`, `0x0015`, `0x002a`, `0x003f`.
- `regMPC_*`: global MPC configuration, reset, CRC, bypass background, pending status, vupdate lock sets, DWB mux, and perfmon selection.
- `regDC_PERFMON15_*`: performance counter/control registers using `_BASE_IDX 3`; the chunk begins after a `DC_PERFMON14` tail using `_BASE_IDX 2`.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*`: output gamma and gamut-remap registers, including LUT index/data/control, RAM A/B piecewise region controls, offsets, slopes, and gamut remap matrix coefficients.
- `regMPCC_MCM0_*` through `regMPCC_MCM3_*`: color-management blocks with shaper LUTs, 3D LUT controls/data, 1D LUT controls/data, RAM A/B region programming, and memory power controls.
- `regMPC_OUT0_*` through `regMPC_OUT3_*`: output mux, denorm/clamp, and output CSC coefficient registers.
- `regABM0_*` and partial `regABM1_*`: adaptive backlight/PWM and histogram/luma-statistics registers. The chunk ends mid-definition for `regABM1_DC_ABM1_BL_MASTER_LOCK_BASE_IDX`.

Dependencies are purely preprocessor-level in this view. Consumers are expected to include this header and pass the symbolic offsets into AMD display register access helpers elsewhere. The paired `_BASE_IDX` macros are part of the register-addressing contract; most visible blocks use base index `3`, while the chunk starts with a preceding `DC_PERFMON14` tail using base index `2`.

Integration-wise, this file is ABI/binary-tooling relevant because these constants encode the hardware MMIO register map for the DCN 3.6 display pipeline. Incorrect offsets or base indices would cause reads/writes to target the wrong hardware registers, affecting display composition, color management, backlight behavior, CRC/perfmon diagnostics, or memory power control.

Risks and study notes:

- Treat as generated hardware data, not hand-authored business logic; manual edits are high risk.
- Repeated blocks use visible strides, which helps audit instance consistency: MPCC `0x15`, OGAM `0x5e`, MCM `0x90`, ABM visible `0x41`.
- The header exposes offsets only, not field masks/shifts or semantic bit meanings.
- Because this is a partial chunk, include guards, generation metadata, earlier/later blocks, and matching mask/shift definitions are not visible and should not be assumed from this snippet alone.

### Chunk 4: `chunk-fda4f2398cea-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

This chunk is a generated-style AMD DCN 3.6 register-offset header. It contains only preprocessor `#define` constants mapping display hardware register names to numeric offsets plus matching `_BASE_IDX` selector constants. The visible region covers display output/backlight, output pixel processing, timing generator, hot-plug detect, DisplayPort, HDMI/TMDS digital encoder, CRC, and perf-monitor blocks.

Important symbol groups:

- `regABM2_*`, `regABM3_*`: Adaptive Backlight Management/PWM and luminance/histogram-related registers, including ambient light, user level, target/current ABM level, duty cycle, ACE slopes/thresholds, luma statistics, histogram bin/result registers, and `BL_MASTER_LOCK`. These use `_BASE_IDX 3`.
- `regDPG[0-3]_*`: Display Pattern Generator controls, ramp/dimensions/color/status, and OPP pipe CRC result registers.
- `regFMT[0-3]_*`: Formatter controls for clamp components, dynamic expansion, bit depth, dither seeds, stereo side-by-side, 4:2:0 memory mapping, and 4:2:2 control.
- `regOPPBUF[0-3]_*`, `regOPP_PIPE[0-3]_*`, `regOPP_PIPE_CRC[0-3]_*`: Output pixel processor buffer, pipe, and pipe CRC controls.
- `regDSCRM[0-3]_DSCRM_DSC_FORWARD_CONFIG`: DSC forward configuration registers.
- `regODM[0-3]_*`: OPTC input/ODM registers for data source, format, bytes per pixel, width, clock, memory config, and underflow threshold.
- `regOTG[0-3]_*`: Output Timing Generator register sets. These are large repeated blocks for timing totals, blank/sync ranges, trigger controls, stereo/interlace/status counters, interrupts, CRC windows/data, global sync/update controls, dynamic refresh rate controls, DTO constants, DSC start position, and pipe update status.
- `regOTG_CRC32[0-3]_*`: 32-bit CRC readback data registers for R/G/B/C channels and AES-related CRC data.
- `regHPD[0-4]_*`: Hot Plug Detect interrupt/status/control/filter/fast-train controls.
- `regDP[0-2]_*`: DisplayPort link, pixel format, MSA, stream, DPHY training/CRC/PRBS/scramble, secondary data/audio packet, MSE/MST-related, DSC, metadata, ALPM, GSP, and symbol counter registers. The `DP2` block is cut off mid-symbol at the end of the chunk.
- `regDIG[0-1]_*`: Digital encoder frontend/backend, HDMI packet/audio/infoframe/generic packet/ACR controls, AFMT, TMDS controls, and DIG version registers.
- `regDC_PERFMON16_*`, `regDC_PERFMON17_*`: Display performance counter control/state/value registers.

Dependencies and integration role are implicit in the macro naming: this header is meant to be included by AMDGPU/DCN display code that uses symbolic register names rather than raw numeric offsets. The paired `_BASE_IDX` values likely select register base arrays used by register access helpers, while the main constants provide register indices/offsets. No functions, types, includes, or conditional compilation are visible in this chunk.

Risks:

- These constants are hardware ABI-like data. A wrong offset or base index can cause reads/writes to the wrong MMIO register, with display bring-up, link training, interrupt, CRC, or power-management failures.
- The repeated per-instance blocks are similar but not always trivially contiguous; editing by hand risks copy/paste errors.
- Some names preserve apparent hardware spelling, e.g. `DRR_CONTOL2`; consumers may depend on that exact macro name.
- This is a partial chunk, beginning in the middle of a file and ending mid-`DP2` definition, so include guards, generation provenance, and subsequent related register blocks are not visible.

Study notes:

- Treat this as register-map data, not behavioral code.
- Compare instance patterns by base address comments: OPP/FMT/DPG blocks advance per instance; OTG blocks advance by larger strides; DP/DIG blocks use separate base comments.
- When tracing driver behavior, search for these macro names in register tables or `REG_*` access wrappers rather than expecting direct logic here.
- Avoid deriving field meanings from this file alone; bit masks/shifts are normally defined in companion headers, while this file provides offsets only.

### Chunk 5: `chunk-fda4f2398cea-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

This chunk is a generated-style AMD DCN 3.6.0 ASIC register offset header. It defines numeric register address macros and matching `_BASE_IDX` macros for display I/O, DisplayPort, HDMI/DIG, AUX/I2C, GPIO, power sequencing, UNIPHY, DSC, and DC perf monitor blocks. There is no executable logic here; the file is an address map consumed by driver code that performs MMIO register access.

Important symbols are grouped by `addressBlock` comments. The visible chunk covers repeated per-instance blocks such as `regDP2_*`, `regDP3_*`, `regDP4_*`, `regDIG2_*`, `regDIG3_*`, `regDIG4_*`, `regAFMT0_*` through `regAFMT4_*`, `regVPG0_*` through `regVPG4_*`, and `regDME0_*` through `regDME4_*`. It also includes shared or indexed control areas: `regDP_AUX0_*` through `regDP_AUX4_*`, `regDC_I2C_*`, `regDIO_*`, `regDCIO_*`, `regDC_GPIO_*`, `regPWRSEQ0_*`/`regPWRSEQ1_*`, `regDSCC0_*` through partial `regDSCC2_*`, `regDSCCIF*`, `regDSC_TOP*`, and `regDC_PERFMON18/19/20_*`.

The `_BASE_IDX` value is consistently `2` in the visible section, indicating these offsets belong to the same register base/index domain expected by AMD register access macros. Address values are hexadecimal register offsets such as `regDP3_DP_LINK_CNTL 0x248a`, `regDC_I2C_CONTROL 0x1e98`, `regDCIO_CLOCK_CNTL 0x286a`, and `regDSCC0_DSCC_CONFIG0 0x300a`.

Dependencies are implicit: this header is meant to be included by AMD DRM/DC register programming code, likely alongside matching mask/shift headers and generated register-list tables. The macro naming convention is the integration contract: callers reference symbolic names like `regDP4_DP_DSC_CNTL` rather than hard-coded offsets.

Integration role: this file maps hardware blocks to driver-visible constants. DisplayPort link setup, HDMI packet/audio programming, AUX/DDC transactions, GPIO/HPD handling, panel power sequencing, UNIPHY routing, DSC configuration, and perf counters all depend on these constants being exact for DCN 3.6.0 hardware.

Risks are mostly data correctness risks. A wrong offset or instance suffix can program the wrong hardware register, causing display bring-up failures, broken link training, AUX/I2C failures, bad audio/infoframes, DSC corruption, or power sequencing issues. Repeated register patterns make copy/paste or generator errors hard to spot manually. Since this is a partial chunk, the header guards, includes, earlier DP/DIG instances, and file-ending consistency are not visible.

Study notes: read this as generated ABI-like hardware metadata, not as normal C logic. Compare repeated instance strides when auditing: DP/DIG/AFMT/VPG/DME blocks advance in recognizable per-instance patterns, while shared blocks like I2C, DIO misc, DCIO, GPIO, and PWRSEQ are singleton or small-instance control planes. For deeper understanding, pair this offset file with the corresponding mask/shift header and the AMD DC code that builds register tables from `reg*` macros.

### Chunk 6: `chunk-fda4f2398cea-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

This chunk is the tail of an AMD DCN 3.6 register-offset header. It contains only preprocessor constants mapping hardware register names to numeric offsets, plus paired `*_BASE_IDX` constants for MMIO register-base selection. There are no functions, structs, control flow, or include dependencies visible in this chunk.

Important symbol groups visible:

- `regDSCC2_*`, `regDSCC3_*`: DSC compressor/controller registers for DSC instances 2 and 3, including PPS config registers, status, interrupt control, memory power control, error counters, rate-buffer fullness, and debug bus rotation.
- `regDSCCIF2_*`, `regDSCCIF3_*`, `regDSC_TOP2_*`, `regDSC_TOP3_*`: DSC interface and top-level DSC control/debug registers.
- `regDC_PERFMON21_*` through `regDC_PERFMON23_*`: display perfmon counter/control/value registers associated with DSC/HPO blocks.
- `regHPO_*`, `regDP_STREAM_MAPPER_*`: high-performance output top-level and stream-mapper controls.
- `regHDMI_*`, `regAFMT5_*`, `regDME5_*`, `regVPG5_*`: HPO HDMI link, FRL, stream encoder, audio format, data-metadata, video packet generator, and transport block registers.
- `regDP_STREAM_ENC[0-3]_*`, `regAPG[0-3]_*`, `regDME[6-9]_*`, `regVPG[6-9]_*`, `regDP_SYM32_ENC[0-3]_*`: four repeated DisplayPort stream encoder pipelines with audio packet generation, metadata packet generation, symbol encoder, CRC, MSA, SDP, panel replay, symbol counting, and memory power controls.
- `regDP_LINK_ENC[0-1]_*`, `regDP_DPHY_SYM32[0-1]_*`: DP link encoder and DP PHY symbol32 control/status/test-pattern/CRC/SAT/VC-rate registers.
- `regDCHVM_*`, `regDLPC_*`: display virtualization/memory and low-power controller registers.
- `regDPIA_*`: DPIA microcontroller/glue/performance/interrupt/status registers for ports 0-3.
- `ixAZALIA_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZF0STREAM*`, `ixAZF0ENDPOINT*`, `ixAZF0INPUTENDPOINT*`: indexed Azalia/HD-audio codec, stream, endpoint, sink-info, descriptor, CRC, and input-endpoint register indices.

Integration role: this header is a low-level ABI between the AMDGPU display driver and DCN 3.6 hardware register maps. Driver code can use these macros with register-access helpers to read/write display, HDMI/DP, audio, DSC, perfmon, DPIA, and power-control registers without hardcoding numeric offsets at each callsite.

Configuration pattern:

- `reg...` macros map MMIO-style register names to offsets such as `0x30bd`, `0x3623`, or `0x13800`.
- Each `reg...` symbol generally has a companion `reg..._BASE_IDX`, commonly `2` or `3` in this chunk.
- `ix...` macros map indexed-register spaces and do not show paired `BASE_IDX` constants here.
- Address-block comments provide hardware block names and base addresses, but the macro values are already flattened offsets/indices used by the driver.

Risks:

- These constants are hardware-contract data; an incorrect value can silently target the wrong register and cause display/audio failures, hangs, bad power behavior, or invalid diagnostics.
- The repeated endpoint/stream blocks are highly copy-paste-like. Small numbering mistakes across `ENC0`-`ENC3`, `ENDPOINT0`-`ENDPOINT7`, or `STREAM0`-`STREAM15` would be hard to detect by inspection.
- The chunk begins mid-file and mid-DSCC2 sequence, so surrounding include guards, generated-file metadata, and earlier register groups are not visible here.
- `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `_DATA` both map to `0x3776`, which may be intentional aliasing, but consumers must treat aliases carefully.

Study notes:

- Read this file as generated register-map data, not as algorithmic code.
- The naming convention encodes block, instance, and register purpose: e.g. `regDP_SYM32_ENC2_*` is DP symbol encoder instance 2; `ixAZF0ENDPOINT4_*` is indexed Azalia function-0 endpoint 4.
- For behavior, pair this offset header with corresponding mask/shift headers and the driver code that invokes register read/write macros.
- When auditing changes, compare repeated instance blocks mechanically rather than manually; most meaningful differences should be instance number, base address, offset range, or suffix.
