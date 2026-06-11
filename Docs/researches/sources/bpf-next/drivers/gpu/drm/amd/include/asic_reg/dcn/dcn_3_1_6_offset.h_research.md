# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Chunk count: 7

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h/chunk-dcbdb1ac03b6-00001-of-00007_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h/chunk-dcbdb1ac03b6-00002-of-00007_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h/chunk-dcbdb1ac03b6-00003-of-00007_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h/chunk-dcbdb1ac03b6-00004-of-00007_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h/chunk-dcbdb1ac03b6-00005-of-00007_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h/chunk-dcbdb1ac03b6-00006-of-00007_research.md` |
| 7 | 1572864-1589634 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h/chunk-dcbdb1ac03b6-00007-of-00007_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-dcbdb1ac03b6-00001-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

**Purpose:** Generated AMD DCN 3.1.6 ASIC register-offset header. It maps symbolic register names to numeric register offsets and companion `_BASE_IDX` selector values for display, audio, memory hub, microcontroller, writeback, interrupt, clock, and VM-related hardware blocks.

**Important symbols/configuration:** The file is entirely preprocessor definitions guarded by `_dcn_3_1_6_OFFSET_HEADER`. Visible register families include `AZCONTROLLER*`, `AZSTREAM*`, `DCCG_*`, `DMCU_*`, `DMCUB_*`, `DWB_*`, `MCIF_WB_*`, `MMHUBBUB_*`, `AZALIA_*`, `DCHUBBUB_*`, and `DCN_VM_CONTEXT*`. Each register has a hex offset, usually paired with `*_BASE_IDX`, which appears to select the register address space/base table. Comments group definitions by `addressBlock` and base address.

**Dependencies:** No C types, functions, or includes are visible. Consumers depend on these macros being included alongside matching mask/shift headers and AMDGPU/DC register access helpers elsewhere. The numeric constants are ABI/hardware-interface data: correctness depends on matching the target ASIC generation.

**Integration role:** This header is consumed by AMD display driver code to build per-ASIC register tables and issue MMIO/register accesses through symbolic names. Repeated indexed blocks define regular hardware instances: HDA/Azalia audio streams/endpoints, DCCG clock controls, DMCU/DMCUB firmware/mailbox registers, writeback/color-processing registers, interrupt routing, hubbub arbitration/watermark controls, and DCN VM context page table registers.

**Risks:** Manual edits are high risk because a wrong offset or `_BASE_IDX` can target the wrong hardware register. Several symbols alias the same offset intentionally, such as data/index views or control/status fields sharing an address, so duplicate values are not necessarily bugs. The provided chunk is partial and ends mid-definition at `regDCN_VM_CONTEXT15_P`, so completeness and final include closure cannot be verified from this view.

**Study notes:** Read this as hardware metadata, not executable logic. The most useful structure is the comment-delimited `addressBlock` grouping plus naming convention: `reg<block><instance>_<register>`. For analysis, compare only within visible blocks and treat base index changes as significant, especially where offsets restart at `0x0000` under different base spaces.

### Chunk 2: `chunk-dcbdb1ac03b6-00002-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

This chunk is a generated-style ASIC register offset header for AMD DCN 3.1.6 display hardware. It contains only preprocessor constants mapping symbolic register names to MMIO register offsets, plus companion `_BASE_IDX` constants. The visible portion covers display VM tail registers, HUBP/HUBPREQ/HUBPRET/cursor blocks for pipes 0-3, DPP0/DPP1 color/scaler blocks, and DC performance monitor blocks.

Important symbols are the `reg...` macros. Each hardware register has a numeric offset, for example `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS 0x060a`, and a matching base-index macro, usually `..._BASE_IDX 2`. Repeated register families are instance-indexed in the macro name: `HUBP0` through `HUBP3`, `HUBPREQ0` through `HUBPREQ3`, `CURSOR0_0` through `CURSOR0_3`, `CNVC_CFG0/1`, `DSCL0/1`, `CM0/1`, and `DC_PERFMON6` through `DC_PERFMON11`.

Dependencies are implicit: this header is meant to be included by AMDGPU/DC display code that builds register tables or uses register-access helper macros. It does not include other headers, declare types, or implement logic. The comments expose hardware address-block names and base addresses, which downstream register-list macros likely rely on for matching offset tables against block instances.

Its integration role is ABI/binary-tooling relevant because these constants encode the hardware register map. Driver code using these macros will read/write display pipe surface addresses, tiling and viewport state, flip timing, cursor state, VM/TLB controls, scaler coefficients, color-management LUTs, CSC matrices, gamma/shaper/blend LUTs, memory power controls, and perf counters. Wrong values here can cause incorrect MMIO access, display corruption, GPU hangs, or silent diagnostics failures.

Risks are mostly data-integrity risks rather than C logic bugs. The chunk begins mid-file and ends mid-line, so include guards, license, and surrounding register groups are not visible. The file appears highly repetitive; copy-generation mistakes in instance numbering, offset progression, or `_BASE_IDX` values would be hard to catch by review alone. The constants also overlap conceptually across replicated hardware blocks, so consumers must use the correct instance macro rather than assuming arithmetic offsets.

Study notes: treat this file as source-of-truth register metadata, not hand-authored business logic. Useful anchors in this chunk are the repeated HUBP pipeline pattern, the DPP color/scaler block split (`CNVC`, `DSCL`, `CM`, `DPP_TOP`), and the paired low/high address registers for surfaces, metadata, cursor, VM aperture, and fault addresses. For compiler or tooling study, this is a large macro-only header that stresses preprocessing, symbol indexing, and generated hardware-description ingestion.

### Chunk 3: `chunk-dcbdb1ac03b6-00003-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

This chunk is a generated-style AMD display hardware register-offset header for DCN 3.1.6. It contains only preprocessor constants: register offset macros named `reg...` and paired `..._BASE_IDX` macros. The visible region starts mid-file and covers DPP instance 1 tail, DPP instances 2-3, MPC/MPCC blocks, MPCC output gamma blocks, and the beginning of MPC output CSC registers.

Important symbol patterns:

- `regCNVC_CFG{2,3}_...`: converter configuration registers for pixel format, format control, floating-point bias/scale, color keying, pre-CSC coefficients, pre-degamma, and pre-realpha.
- `regCNVC_CUR{2,3}_...`: cursor registers for control, cursor colors, and FP scale/bias.
- `regDSCL{2,3}_...`: display scaler registers for filter taps, scale ratios/init values, overscan, recout/MPC sizing, line buffer format/memory, and memory power control/status.
- `regCM{2,3}_...`: color-management blocks, including post-CSC, gamut remap, gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), shaper LUTs, 3D LUT access, HDR multiplier, dealpha, coefficient format, memory power, and debug index/data.
- `regDPP_TOP{1,2,3}_...`: DPP control, soft reset, CRC values/control, and host read control.
- `regDC_PERFMON{12,13,14,15}_...`: display performance monitor control/state/counter registers.
- `regMPCC{0,1,2,3}_...`: multi-plane compositor channel selection, OPP routing, blending control/gains/background color, memory power, and status.
- `regMPC_...`: global MPC clock/reset/CRC/perfmon, vupdate lock sets, pending status, host read, DWB mux, and output mux/denorm/CSC registers.
- `regMPCC_OGAM{0,1,2,3}_...`: MPCC output gamma LUT and region registers plus gamut-remap matrix registers.

Configuration structure is conveyed by address-block comments and base indices. DPP-related blocks in this chunk use `_BASE_IDX 2`; MPC/MPCC-related blocks use `_BASE_IDX 3`. Offsets are mostly sequential within repeated hardware instances, e.g. MPCC blocks step by `0x20`, MPCC OGAM blocks step by `0x80`, and many CM register groups repeat for channels/instances.

Dependencies are implicit: this header is meant to be included by AMD DRM DCN register tables or macros that combine `reg...` offsets with separate mask/shift headers and MMIO access helpers. The chunk itself has no includes, types, functions, or runtime logic.

Integration role: it is ABI/binary-tooling-relevant because these constants define exact MMIO register addresses used by the kernel driver to program display hardware. Any consumer must use the correct register offset and base index pair for the DCN 3.1.6 ASIC revision.

Risks:

- A single incorrect offset or `_BASE_IDX` can target the wrong hardware register.
- The file is repetitive and likely generated; manual edits are high risk.
- This chunk is partial, beginning mid-definition and ending mid-line at `regMPC_OUT2_CSC_MODE`, so surrounding guards, includes, generation metadata, and remaining register definitions are not visible.
- Similar names across instances (`CM2` vs `CM3`, `OGAM1` vs `OGAM2`) make copy/paste mistakes easy.

Study notes: read by hardware block first, not linearly. Map prefixes to display pipeline stages: CNVC for conversion/cursor, DSCL for scaling, CM for color management, DPP_TOP for DPP control, MPCC/MPC for composition and output routing, OGAM for output gamma. The paired `_BASE_IDX` values are as important as the offsets when following how register access macros resolve final addresses.

### Chunk 4: `chunk-dcbdb1ac03b6-00004-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

This chunk is a C preprocessor register-offset map for AMD DCN 3.1.6 display hardware. It contains only `#define` constants: each `reg...` symbol maps a hardware register name to a numeric offset, and each paired `..._BASE_IDX` maps that register to a base-address index, mostly `2` or `3`.

Important visible register groups:

- `MPC_OUT2/3_CSC_*`: output color-space-conversion mode and matrix coefficient registers.
- `MPC_RMU*`: RMU control, shaper LUT programming, RAM A/B region controls, 3D LUT data/index/control, normalization, and output offsets.
- `ABM0` through `ABM3`: ambient/backlight management PWM levels, ACE controls, luma statistics, histogram bins/results, and master lock registers.
- `DPG`, `FMT`, `OPPBUF`, `OPP_PIPE`, `OPP_PIPE_CRC`: per-output-pipe display pattern generation, formatting/dither/clamp, output pipe buffering, pipe control, and CRC capture.
- `DSCRM*`, `OPP_TOP`, `DC_PERFMON16`: DSC forwarding, OPP top-level controls, and performance counter registers.
- `ODM0` through `ODM3`: OPTC input/global/data-format/width/clock/memory configuration.
- `OTG0` through `OTG3`: timing generator totals, blank/sync controls, status counters, update locks, interrupts, CRC windows/results, global sync, DRR, DSC start, and spare registers.
- `HPD0` through `HPD4`: hotplug-detect status/control/filter registers.
- `DP0` and partial `DP1`: DisplayPort link, stream, DPHY, secondary-data, MSE/MSO/DSC/metadata/ALPM/GSP registers.
- `DIG0`: digital frontend/backend, HDMI metadata/audio/infoframe/generic packet, ACR, TMDS, version, and disable controls.

There are no functions, structs, includes, or runtime logic in the visible chunk. Its dependency surface is the C preprocessor and the AMD display driver code that includes this header to perform MMIO register access. The paired `regFOO` and `regFOO_BASE_IDX` naming convention is the key integration contract.

Risks are mainly hardware-ABI risks: wrong offsets or base indices can program the wrong MMIO register. The file appears generated or table-derived; manual edits are risky. Repeated instance blocks have regular offset patterns but also intentional gaps, so consumers should not derive missing addresses arithmetically unless another source explicitly allows it. This chunk is partial: it begins mid-definition area and ends inside the `DP1` block, so file guards, provenance comments, and later register blocks are not visible here.

Study notes: read this as a hardware register namespace, not application logic. The address-block comments are useful landmarks for display pipeline stages: MPC/RMU color processing, OPP output formatting, OPTC/OTG timing, DIO HPD/DP/DIG link output. The `BASE_IDX` split is as important as the numeric offset because register access helpers typically need both pieces to reach the correct hardware aperture.

### Chunk 5: `chunk-dcbdb1ac03b6-00005-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

This chunk is a generated-style AMD DCN 3.1.6 register-offset header. It contains only C preprocessor constants mapping display hardware register names to MMIO/register-offset values, plus paired `*_BASE_IDX` constants. The visible portion covers DisplayPort, HDMI/DIG, AFMT audio, VPG generic packet, DME, AUX, I2C/DDC, DIO misc, DCIO, GPIO, and UNIPHY register blocks.

Important symbols are the large families of `#define reg...` constants. Repeated instance groups include `regDP1_*` through `regDP4_*` for DisplayPort link/video/secondary packet/MST/DSC controls, `regDIG1_*` through `regDIG4_*` for digital frontend/backend and HDMI/TMDS controls, `regAFMT0_*` through `regAFMT4_*` for audio formatting, `regVPG0_*` through `regVPG4_*` for generic packet/metadata handling, and `regDP_AUX0_*` through `regDP_AUX4_*` for DP AUX transactions. Most visible `*_BASE_IDX` values are `2`, likely selecting a register aperture/index used by AMD register access macros.

Dependencies are implicit rather than expressed in this chunk: consumers must include this header alongside matching mask/shift headers and AMDGPU/DC register access helpers. These macros are raw names and numeric offsets; they do not provide typing, bitfield layout, validation, or access semantics by themselves.

Its integration role is ABI/binary-tooling-relevant: these constants define the contract between the driver and DCN 3.1.6 display hardware. Higher-level display code can use symbolic register names while programming precise offsets for link training, stream setup, audio packets, AUX/I2C/DDC, GPIO/HPD, DCIO clocking, and PHY routing.

Risks are typical for generated hardware headers. A wrong offset or wrong instance mapping can silently program the wrong register, causing display bring-up failures, link-training bugs, audio/metadata breakage, or power/PHY side effects. The chunk starts mid-file and ends mid-definition at `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED31`, so include guards, provenance comments, earlier DP0/DIG0 blocks, and later definitions are not visible here. The many repeated instance blocks make copy/paste or generator drift hard to detect manually.

Study notes: observe the regular offset stride between instances, for example DP2/DP3/DP4 blocks advance by `0x100`, DIG blocks similarly step by instance, AFMT/VPG/DME groups align around each DIG instance, and AUX blocks step through compact ranges. The `addressBlock` comments are useful anchors for understanding which hardware sub-block a register family belongs to. Treat `RESERVED` UNIPHY macro registers carefully: visible names expose addressability but not meaning.

### Chunk 6: `chunk-dcbdb1ac03b6-00006-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

This chunk is a generated AMD DCN 3.1.6 register-offset header. It contains only preprocessor constants mapping symbolic register names to MMIO/indirect-register offsets and `_BASE_IDX` selector values. There is no executable logic, type definition, or local validation in the visible portion.

Important register groups visible here:

- `regDCIO_UNIPHY5_*` and `regDCIO_UNIPHY6_*`: reserved UNIPHY macro control offsets, mostly sequential reserved slots.
- `regPWRSEQ0_*` / `regPWRSEQ1_*`: panel power sequencing, GPIO power-sequence control, backlight PWM, delay/ref-divider, and spare registers.
- `regDSCC{0,1,2}_*`, `regDSCCIF{0,1,2}_*`, `regDSC_TOP{0,1,2}_*`: Display Stream Compression controller, interface, top control, PPS config, error/status, rate-buffer, memory-power, and debug registers.
- `regDC_PERFMON19` through `regDC_PERFMON22`: display performance counter/control/status register sets.
- HPO-related blocks: `regHPO_TOP_*`, `regDP_STREAM_MAPPER_CONTROL*`, HDMI stream encoder AFMT/DME/VPG blocks, DP stream encoders `0..3`, APG blocks, DME blocks, VPG blocks, DP SYM32 encoders, DP link encoders, and DP DPHY SYM32 blocks.
- `regDCHVM_*`: display HVM/RIOMMU-related control/status offsets.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: VGA sequencer/CRT/graphics/attribute indexed-register constants.
- `ixAZALIA_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZF0STREAM*`, `ixAZF0ENDPOINT*`, `ixAZF0INPUTENDPOINT*`: Azalia/HD-audio codec, stream, endpoint, sink-info, descriptor, CRC, and pin/control indexed-register constants.

Dependencies are implicit: downstream AMDGPU/DC display code will include this header and pass these macros into register access helpers that understand register address spaces and `_BASE_IDX` values. The visible constants distinguish direct register-style names prefixed `reg` from indexed-register names prefixed `ix`.

Integration role: this file is part of the ASIC register database for DCN 3.1.6. It provides the ABI-like hardware contract between driver source and display/audio hardware blocks. Correctness depends on exact numeric values, naming consistency, and matching companion mask/shift headers or generated register lists elsewhere.

Risks:

- Any typo in an offset or `_BASE_IDX` can route reads/writes to the wrong hardware register.
- Repeated patterned blocks, especially `DSCC`, `DP_SYM32_ENC`, `AZF0ENDPOINT`, and stream indices, are easy to edit incorrectly by hand.
- The chunk begins mid-definition context, so earlier include guards, file provenance, and preceding macro continuity are not visible.
- Some aliases intentionally share values, e.g. `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `_DATA` both map to `0x3776`; consumers must know whether this is expected.

Study notes: treat this as generated hardware metadata, not normal handwritten C. When tracing behavior, search for these symbols in AMD display code to find register programming paths. Compare same-index blocks side by side to understand per-instance offset spacing, but avoid assuming semantic behavior from names alone without the corresponding bitfield definitions.

### Chunk 7: `chunk-dcbdb1ac03b6-00007-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

This chunk is a generated-style AMDGPU DCN 3.1.6 register-offset header fragment. It defines symbolic indirect register indices for Azalia HD-audio codec input endpoint blocks, specifically `AZF0INPUTENDPOINT1` through `AZF0INPUTENDPOINT7`, with the visible complete repeated blocks for endpoints 2-7 and a tail of endpoint 1.

Important symbols are `#define` constants named `ixAZF0INPUTENDPOINT<N>_...`, each mapping a codec/converter/pin-control register name to a small hex index. The repeated endpoint layout includes converter capability/control offsets `0x0001`-`0x0006`, pin parameter/control offsets around `0x0020`-`0x0024`, multichannel/HBR offsets `0x0036`-`0x0038`, channel/hotplug/configuration offsets `0x0053`-`0x0056`, and LPIB/status/infoframe offsets `0x0064`-`0x0068`. Each block is annotated as `addressBlock: azf0inputendpoint<N>_inputendpointind` with `base address: 0x0`.

The file has no functions, types, or runtime logic in this chunk. Its integration role is compile-time hardware register naming: driver code can use stable symbolic names instead of raw Azalia endpoint indirect indices. Dependencies are implicit preprocessor inclusion and consumers that know how to combine these `ix...` indirect offsets with the proper indexed register access mechanism.

Risks are mostly ABI/hardware-description risks: any wrong numeric offset silently targets the wrong codec register, which could break audio stream setup, hotplug reporting, channel allocation, LPIB reads, or infoframe/status handling. The repetition across endpoints makes copy/paste or generation errors hard to spot manually, so comparisons against hardware register specs or adjacent generated headers are important.

Study notes: this chunk shows endpoint instances sharing an identical register map while differing only by endpoint number in the symbol prefix and address-block comment. The trailing `#endif` indicates this is the end of a guarded header, but the guard name and earlier register blocks are outside the provided chunk.
