# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Chunk count: 7

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h/chunk-9c917c5bc45d-00001-of-00007_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h/chunk-9c917c5bc45d-00002-of-00007_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h/chunk-9c917c5bc45d-00003-of-00007_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h/chunk-9c917c5bc45d-00004-of-00007_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h/chunk-9c917c5bc45d-00005-of-00007_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h/chunk-9c917c5bc45d-00006-of-00007_research.md` |
| 7 | 1572864-1824689 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h/chunk-9c917c5bc45d-00007-of-00007_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9c917c5bc45d-00001-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

- **Purpose:** Preprocessor-only register offset map for AMD DCN 3.0.0 display hardware. It assigns symbolic names to MMIO register offsets and companion `*_BASE_IDX` selectors, grouped by hardware block via `addressBlock` comments. This is ABI-relevant low-level plumbing: driver code uses these constants to hit exact hardware registers.

- **Important symbols/configuration:**
  - Naming pattern is `mm<REGISTER_NAME>` for offsets and `mm<REGISTER_NAME>_BASE_IDX` for register base routing.
  - The file covers many display sub-blocks visible in this chunk: `VGA`, `DCCG`, `DC_PERFMON[0-7]`, `DMU`/`DMCU`/`DMCUB`, `MMHUBBUB`, `MCIF_WB`, `AZALIA`/HDA audio, `DCHUBBUB`, `DCN_VM_CONTEXT[0-15]`, `HUBP[0-1]`, `HUBPREQ[0-1]`, `HUBPRET[0-1]`, and cursor blocks.
  - Repeated instance patterns are explicit, not computed: e.g. `OTG0..5`, `DPPCLK0..5`, `DOMAIN0..21`, `VM_CONTEXT0..15`, `HUBP0/1`, `AZF0STREAM0..15`.
  - Some registers intentionally alias the same offset under different names, e.g. VGA indexed/data ports and legacy aliases; `regHDMICHARCLK0_CLOCK_CNTL` and `mmHDMICHARCLK0_CLOCK_CNTL` share the same value.
  - There are literal duplicate defines, e.g. `mmVGA_MEM_WRITE_PAGE_ADDR` appears twice with the same value. That suggests generated source rather than hand-maintained code.

- **Dependencies:**
  - Depends only on the C preprocessor and include guards.
  - In practical use it likely pairs with bitfield/mask headers and MMIO access helpers elsewhere, but those are not shown here.
  - `BASE_IDX` values are part of the calling convention for surrounding register access code; they distinguish register spaces even when raw offsets repeat.

- **Integration role:**
  - This header is a hardware-description table for the AMD DRM display stack.
  - Driver components for clocking (`DCCG`), power-gating (`DMU`, `DCPG`), firmware mailboxes (`DMCU`, `DMCUB`), memory hub/arbitration (`MMHUBBUB`, `DCHUBBUB`), VM/page tables (`DCN_VM_*`), scanout/fetch (`HUBP*`, `HUBPREQ*`, `HUBPRET*`), cursors, writeback, and HDA/DP audio all consume these symbols when programming registers.
  - The visible `HUBP0/1` and `HUBPREQ0/1` sections show how per-pipe register files are flattened into named constants rather than parameterized formulas.

- **Risks:**
  - No type safety or semantic protection: any caller can use the wrong register name, wrong block, or wrong `BASE_IDX`.
  - Aliased offsets make naive text search ambiguous; the same address may serve indexed-data or legacy compatibility roles.
  - Hardware-generation specificity is absolute. Using this header with non-DCN-3.0.0 programming logic would silently target wrong registers.
  - Partial chunk warning: this excerpt ends mid-definition stream (`DC_PERFMON7...`), so conclusions should stay limited to the visible register groups only.

- **Study notes:**
  - Treat the `addressBlock` comments as the real structure; the file is easier to understand block-by-block than linearly.
  - `*_BASE_IDX` is as important as the numeric offset; offsets are not globally unique.
  - Repeated families are useful anchors for understanding the display pipeline:
    - `DCCG` = clocks/DTOs/resync.
    - `DMU`/`DMCU`/`DMCUB` = microcontroller, firmware regions, interrupts, mailboxes.
    - `DCHUBBUB`/`MMHUBBUB` = hub, arbitration, VM, warmup, memory power.
    - `HUBP`/`HUBPREQ`/`HUBPRET` = per-plane fetch, TTU/prefetch, retention/read-line control.
    - `AZALIA` blocks = display audio codec/controller stream/endpoint registers.
  - Because this is generated-style data, correctness review should focus on naming/offset consistency, aliasing, and block boundaries rather than algorithmic behavior.

### Chunk 2: `chunk-9c917c5bc45d-00002-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

This chunk is a register-offset map for AMD DCN 3.0.0 display hardware. It contains only `#define` constants, not behavior: symbolic MMIO register names like `mmHUBP2_DCSURF_SURFACE_CONFIG` map display pipeline blocks to fixed offsets, with companion `*_BASE_IDX` values. The visible portion covers repeated per-instance register banks for HUBP/HUBPREQ/HUBPRET/CURSOR blocks (`2` through `5`), DC performance monitors (`DC_PERFMON8` through `DC_PERFMON12`, with the tail of `7`), and DPP pipeline blocks for `DPP0` and part of `DPP1`.

Important symbol families:
- `mmHUBP*_*`: hubp surface/viewport/request sizing/clock/vm config registers for display plane fetch.
- `mmHUBPREQ*_*`: surface addresses, flip state, TTU/QoS, VM aperture, prefetch, vblank/flip timing, cursor delivery, memory power control.
- `mmHUBPRET*_*`: prefetch/return path control and read-line monitoring.
- `mmCURSOR0_*_*`: cursor surface address, size, position, hotspot, stereo, DMDATA, and cursor memory power state.
- `mmDPP_TOP*_*`, `mmCNVC_CFG*_*`, `mmDSCL*_*`, `mmCM*_*`: display pipe processor control, format conversion, scaler, and color-management blocks, including large LUT/gamma/shaper/3DLUT register ranges.
- `mmDC_PERFMON*_*`: per-block performance counter/control registers.

Configuration structure is encoded by naming and comments:
- `// addressBlock:` comments identify hardware sub-blocks.
- `// base address:` comments show each replicated instance’s register window origin.
- Suffix conventions matter: `_HIGH` for upper address bits, `_C` for chroma/secondary plane variants, `_STATUS` vs `_CTRL`, `_INDEX`/`_DATA` for LUT programming interfaces.

Dependencies and integration role:
- This header is meant to be consumed by AMD DRM/DC display driver code that performs register reads/writes; it likely pairs with separate mask/shift headers for bitfields and with register access helpers elsewhere in the tree.
- It is ABI-relevant in the hardware sense: these constants must match the ASIC register layout exactly or display programming breaks.
- The repeated block structure suggests higher-level code can use instance-specific register tables/macros to program multiple planes and DPPs uniformly.

Risks visible from the chunk:
- This file is highly copy-patterned and likely generated; manual edits would be error-prone.
- Misusing adjacent families such as `HUBP*` vs `HUBPREQ*`, or `*_ADDRESS` vs `*_ADDRESS_HIGH`, would silently target the wrong register.
- The uniform `*_BASE_IDX 2` values in this chunk imply dependence on an external register addressing convention; incorrect interpretation there could break MMIO access.
- Because this is a partial chunk, full instance coverage and any aliasing/guard macros outside this range cannot be assessed here.

Study notes:
- The strongest pattern is per-instance replication: `HUBP2`/`3`/`4`/`5`, `DPP0`/`1`, and matching perfmon blocks.
- Address progressions are regular, which helps when tracing driver code that computes per-pipe register groups.
- For display bring-up/debug, the most operationally important clusters in this chunk are surface address/flip registers, scaler registers, color-management LUT registers, and perfmon counters.
- Treat this as data, not logic: the key research task is mapping these names to the driver code paths that program planes, cursor, scaling, color transforms, and performance monitoring.

### Chunk 3: `chunk-9c917c5bc45d-00003-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

This chunk is a generated register-offset table for DCN 3.0.0 display hardware. It contains only preprocessor macros, mapping symbolic MMIO register names to hex offsets plus a companion `_BASE_IDX` macro, and is organized by `addressBlock` comments that identify hardware sub-blocks and base addresses.

Purpose and structure:
- The file is an address map, not executable logic. Drivers use these constants to read/write display pipeline registers without hardcoding raw offsets.
- This slice covers the tail of `CM1`, then `DC_PERFMON13`, and large repeated register families for DPP instances `2` through `5`.
- Repetition is highly regular: each pipeline instance exposes the same functional blocks with a different numeric suffix and offset range.

Important symbols visible here:
- `mmDPP_TOP{2..5}_*`: top-level DPP controls, soft reset, CRC, host read.
- `mmCNVC_CFG{2..5}_*`: input format conversion / pre-processing registers, including pixel format, FP bias/scale, color keying, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, pre-realpha.
- `mmCNVC_CUR{2..5}_*`: cursor control/color/scale-bias registers.
- `mmDSCL{2..5}_*`: scaler and line-buffer programming, including tap RAM access, horizontal/vertical scale ratios, init values, overscan, recout size, MPC size, memory power control/status.
- `mmCM{2..5}_*`: color-management pipeline registers. Visible groups include post-CSC, gamut remap, gamma correction (`GAMCOR_*`), blend gamma (`BLNDGAM_*`), HDR multiplier, shaper LUTs, 3D LUT programming, and memory power control/status.
- `mmDC_PERFMON{13..16}_*`: per-pipeline performance monitor / counter control and sampled value registers.
- `_BASE_IDX` is consistently `2` in this chunk, suggesting a shared register-base indexing scheme used by consumers.

Dependencies and integration role:
- This header depends only on the C preprocessor in the visible chunk.
- Its real dependency is external: code that performs MMIO access and chooses the right macro per ASIC block/pipeline instance.
- The `addressBlock` comments and repeated naming scheme are the main integration contract: higher-level display code can select the correct DPP/CM/DSCL/CNVC register family by instance number.

Risks:
- Because this file is pure data, the main failure mode is wrong offsets or mismatched instance suffixes, which would silently program the wrong hardware block.
- The repetitive layout makes copy/paste or generation errors hard to spot in review.
- Similar names across `GAMCOR`, `BLNDGAM`, `SHAPER`, and `3DLUT` raise the risk of using the right register family with the wrong stage of the color pipeline.
- `_BASE_IDX` being constant here may hide assumptions; consumers must still pair the right base block with the right offset family.

Study notes:
- Read this as a hardware map grouped by display-pipe stage: `DPP_TOP -> CNVC_CFG/CUR -> DSCL -> CM -> PERFMON`.
- The suffix number is the key axis: same functional register set, different DPP instance.
- Within `CM*`, the chunk shows a full HDR/color pipeline progression: matrix transforms, gamma/blend gamma, shaper LUTs, then 3D LUTs.
- Since this is only a partial view, conclusions should be limited to naming, offset layout, and block repetition visible in the chunk.

### Chunk 4: `chunk-9c917c5bc45d-00004-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

Purpose: this chunk is a register-offset catalog for DCN 3.0.0 display hardware. It contains only `#define` constants mapping symbolic register names to MMIO offsets, grouped by `addressBlock` comments. It is data/ABI-style source rather than executable logic.

Important symbols and configuration:
- `mmCM5_*` covers a large color-management block for pipe/component 5: blend gamma RAM A/B programming, HDR multiply, shaper LUT/RAM programming, 3D LUT access, coefficient format, and memory-power controls. The naming shows indexed LUT programming registers such as `*_LUT_INDEX`, `*_LUT_DATA`, `*_READ_WRITE_CONTROL`.
- `mmFMT[0-5]_*`, `mmDPG[0-5]_*`, `mmOPPBUF[0-5]_*`, `mmOPP_PIPE[0-5]_*`, `mmOPP_PIPE_CRC[0-5]_*` define repeated Output Pixel Processor-related instances: format/clamp/dither, display-pattern generator, output buffer, pipe control, and pipe CRC capture.
- `mmDSCRM[0-5]_DSCRM_DSC_FORWARD_CONFIG` exposes per-instance DSC routing/forwarding control.
- `mmODM[0-5]_*` defines Output Data Merger input/global/data-format/memory registers.
- `mmOTG[0-5]_*` is the largest repeated family: timing-generator registers for totals, blanking, sync, interrupts, stereo, snapshot, CRC windows/data, DRR, DTO, update locks, and request control.
- `mmDC_I2C_*`, `mmHPD[0-5]_*`, `mmDP_AUX[0-2]_*` cover display I/O control: I2C/DDC engines, hot-plug-detect lines, and DisplayPort AUX engines.
- `mmDC_PERFMON17/18/19/20_*` define performance-monitor blocks attached to different display subdomains.
- Nearly every symbol has a paired `*_BASE_IDX` and in this chunk they are consistently `2`, which is a configuration datum consumers likely use when indexing register-base tables.

Dependencies and integration role:
- This header is meant to be consumed by low-level AMD display driver code that performs register reads/writes; by itself it does not define bitfields or semantics.
- It likely pairs with companion headers for masks/shifts/fields for the same ASIC generation; this file only answers “where is the register,” not “how are bits laid out.”
- The `addressBlock` and `base address` comments are part of the integration contract: repeated blocks (`FMT0`..`FMT5`, `OTG0`..`OTG5`, etc.) are laid out with regular per-instance spacing, which higher-level display-pipe code can exploit when selecting a hardware instance.

Risks:
- Because this is raw macro data, any wrong offset silently misprograms hardware; review burden is high and ordinary C type checking provides no protection.
- The repeated-instance naming makes copy/paste or off-by-one mistakes easy, especially when code selects among `0`-`5` blocks.
- Offsets, `addressBlock` base comments, and `*_BASE_IDX` can be confused; consumers must know whether a macro is already a final register index or must be combined with another base.
- This chunk is partial and ends mid-`DP_AUX2` block, so any analysis of complete AUX coverage must defer to later chunks.

Study notes:
- Treat this file as an address map. Read it alongside field-definition headers and the register-access helpers in DCN code.
- The visible subsystems form a useful mental pipeline: color management (`CM5`) -> output formatting/pattern/buffer (`FMT/DPG/OPPBUF/OPP_PIPE`) -> output merge/timing (`ODM/OTG`) -> external link/control (`I2C/HPD/DP_AUX`).
- The regular instance structure is the main pattern worth memorizing; semantic meaning comes mostly from the register names, not from code in this header.

### Chunk 5: `chunk-9c917c5bc45d-00005-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

This chunk is a generated register-offset map for AMD DCN 3.0.0 display hardware. It does not implement logic; it assigns stable MMIO register addresses to preprocessor macros, grouped by hardware block via `// addressBlock` comments and paired `*_BASE_IDX` constants. The visible span covers DisplayPort AUX engines (`DP_AUX3`-`DP_AUX5`), six repeated display-output pipelines (`VPG`, `AFMT`, `DME`, `DIG`, `DP` for instances `0`-`5`), DCIO/GPIO control space, and the start of DSC/DSCC/PerfMon blocks.

Important symbols are the repetitive `mm...` macros such as `mmDP0_DP_LINK_CNTL`, `mmDIG3_HDMI_CONTROL`, `mmAFMT5_AFMT_AUDIO_PACKET_CONTROL`, `mmDC_GPIO_DDC1_MASK`, and `mmDSCC0_DSCC_PPS_CONFIG0`. The pattern is structural: each pipeline instance advances by a fixed offset (`DIG0` at `0x208b`, `DIG1` at `0x218b`, etc.; `DP0` at `0x2108`, `DP1` at `0x2208`, etc.), which strongly suggests templated generation from ASIC metadata. `*_BASE_IDX` is uniformly `2` in this chunk, so caller code likely uses it as part of a larger register-addressing scheme rather than as a per-register distinction.

Dependencies are indirect rather than textual in this header: other driver code must consume these macros with MMIO read/write helpers and separate bitfield definitions to perform actual hardware programming. Integration-wise, this file is ABI-relevant inside the kernel driver because it defines the numeric contract between software and the display engine blocks: AUX link management, HDMI/TMDS packet/audio control, DP link training and secondary-data transport, GPIO/DDC/HPD wiring, and DSC compression programming.

Main risks are maintenance and correctness. A single wrong numeric offset or mis-grouped macro would silently target the wrong register and could break link training, audio/infoframe output, GPIO/DDC behavior, or DSC setup. The heavy repetition also makes manual review hard, so pattern validation is more useful than line-by-line reading. Study notes: read this file by block family, not by individual macro; treat `VPG/AFMT/DME/DIG/DP` as per-pipe replicas, `DCIO/DC_GPIO` as shared board-level I/O control, and `DSC/DSCC` as compression-control space. This chunk is also partial and ends mid-definition (`mmDSCC1_DSCC_PPS_CO...`), so conclusions should stay limited to the visible register map.

### Chunk 6: `chunk-9c917c5bc45d-00006-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

This chunk is a register-offset catalog for AMD DCN 3.0 display hardware. It contains only `#define` macros mapping named hardware registers to MMIO offsets plus `*_BASE_IDX` values, grouped by address-block comments. The visible portion covers DSC/DSCC display-compression blocks (`DSC_TOP2`..`DSC_TOP5`, `DSCC2`..`DSCC5`), display performance monitors (`DC_PERFMON22`..`27`), display writeback (`DWB_*`), MPC blending/color hardware (`MPCC*`, `MPCC_OGAM*`, `MPC_*`, `MPC_RMU*`), and related LUT/gamut-remap/color-space-conversion control.

Important symbols are the repeated per-instance register families. For DSC blocks, `mmDSCCx_DSCC_CONFIG*`, `STATUS`, `INTERRUPT_CONTROL_STATUS`, `PPS_CONFIG0..22`, error counters, rate-buffer fullness registers, and debug registers describe the programming surface for Display Stream Compression engines. `mmDC_PERFMONxx_*` exposes per-block counter control/state/value registers for profiling. `mmDWB_*` and `mmFC_*` cover writeback enable, memory power, flow/window/source sizing, CRC, host read, overflow, and soft reset. `mmDWB_OGAM_*` and `mmDWB_GAMUT_REMAP*` add output gamma/gamut programming. `mmMPCC0..5_*` define per-compositor controls such as top/bottom source selection, gains, background color, power, and status. `mmMPCC_OGAM0..5_*`, `mmMPC_OUT*_*`, and `mmMPC_RMU*_*` expose large LUT- and matrix-programming surfaces for output gamma, gamut remap, output CSC/denorm/clamp, and tone/shaper logic.

Dependencies in the visible code are structural rather than lexical: these offsets are meant to be paired with corresponding bitfield/mask headers and low-level register read/write helpers elsewhere in the driver. The address-block comments and `*_BASE_IDX` values are important integration metadata; the visible chunk uses base index `2` for DSC/DWB-side blocks and `3` for MPC-side blocks, which likely select different register aperture tables in caller code. Because this file is just numeric definitions, its correctness is tightly coupled to generated hardware register databases and to any code that assumes consistent per-instance spacing.

Integration role is hardware-facing and ABI-relevant at the silicon interface. Driver code will use these constants to program compression PPS tables, inspect error/debug counters, manage writeback, wire MPC blending paths, and load LUTs/matrices for color processing. The strong repetition across instances (`2`..`5`, `0`..`5`) suggests the driver can template logic across multiple pipes/engines while swapping only the symbol prefix.

Main risks are silent hardware misprogramming if even one offset or base index is wrong, especially in the repeated instance blocks where copy-generation mistakes are hard to spot manually. The chunk starts mid-definition (`...CONFIG13_BASE_IDX 2`), so it is only a partial view; any analysis of block completeness should be treated cautiously. Another practical risk is that this header carries no semantic validation: names encode purpose, but legal values, sequencing rules, and synchronization requirements must come from companion field-definition headers and programming code.

Study notes: read this as an address map, not behavior. Track blocks by the `addressBlock` comments first, then note the repeated per-instance schema. For understanding runtime behavior, the most useful next step would be to find the driver code that writes `DSCC*_PPS_CONFIG*`, `DWB_OGAM_*`, `MPCC*_CONTROL`, and `MPC_OUT*_CSC_*`, since those call sites reveal programming order and expected value formats.

### Chunk 7: `chunk-9c917c5bc45d-00007-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

This chunk is the tail of a generated DCN 3.0 register-offset header. Its purpose is to bind symbolic register names to fixed MMIO or indexed-register offsets, grouped by hardware `addressBlock` comments and paired with `*_BASE_IDX` selectors that indicate the register aperture/context.

Important visible symbol groups:
- `mmMPC_RMU0/1/2_*`: large repeated tables for MPC RMU shaper and 3D LUT programming. Visible controls cover shaper offsets/scales, LUT index/data/write masks, piecewise region programming (`RAMA_REGION_*`, `RAMB_REGION_*`), and 3DLUT output normalization/offsets.
- `mmDC_PERFMON28_*`, `mmDC_PERFMON29_*`: display performance monitor counter/control/state registers.
- `mmAFMT6_*`, `mmVPG6_*`, `mmDME6_*`: audio formatter, video packet generator, and DME control blocks for pipe/instance `6`.
- `mmHPO_TOP_CLOCK_CONTROL`: top-level HPO clock control register.
- `mmABM0_*` through `mmABM5_*`: repeated adaptive backlight management blocks with PWM controls, ACE thresholds/slopes, histogram/luma statistics, sample rates, and histogram result bins.
- `mmCORB_*`, `mmRIRB_*`, `mmIMMEDIATE_*`, `mmDMA_POSITION_*`: HDA/Azalia controller registers.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: classic VGA indexed register IDs.
- `ixAZALIA_*`, `ixAZF0STREAM*_*`, `ixAZF0ENDPOINT*_*`, `ixAZF0INPUTENDPOINT*_*`: Azalia codec, stream, endpoint, and input-endpoint indexed register maps.

Dependencies and structure:
- This header is data-only: no functions, types, or logic, just `#define`s plus `addressBlock`/`base address` comments.
- It depends on external register-access code knowing how to combine the numeric offset with the appropriate base aperture and whether the symbol is `mm*` MMIO-style or `ix*` indexed-register style.
- Repetition across instances is systematic: RMU0/1/2, ABM0-5, stream0-15, endpoint0-7, inputendpoint0-7. That suggests callers are expected to select instance-specific macros rather than compute offsets ad hoc.

Integration role:
- This file is an ABI-adjacent hardware contract. Driver code can use these constants to target exact DCN/HDA/VGA hardware registers without embedding raw numbers.
- The `*_BASE_IDX` values are part of that contract; most display/MMIO blocks here use `3`, while Azalia/VGA indexed blocks use `0` or `1`. Correct block/context selection is as important as the offset itself.

Risks in this chunk:
- Many registers intentionally alias the same offset under different semantic names, e.g. `mmCORB_WRITE_POINTER` and `mmCORB_READ_POINTER` both at `0x0000`, and several control/status/size triplets sharing offsets. Misunderstanding the access path or subfield layout would cause incorrect programming.
- The instance-heavy repetition makes copy/paste or wrong-instance bugs easy; `ABM0`..`ABM5` and endpoint/stream families are visually similar but distinct.
- This is only an offset header: no bitfields, access widths, reset values, or sequencing rules are present here. Safe use requires companion mask/shift definitions or programming documentation not visible in this chunk.
- Because it is likely generated, manual edits would be fragile unless the generation source is updated.

Study notes:
- Read by block, not linearly: `MPC/RMU`, `PERFMON`, `AFMT/VPG/DME`, `ABM`, `HDA/Azalia`, `VGA`.
- Naming convention is informative: `CONTROL`, `STATUS`, `INDEX`, `DATA`, `READ_WRITE_CONTROL`, `OUT_OFFSET_*`, `HG_RESULT_*`, `AUDIO_DESCRIPTOR*`, `SINK_INFO*`.
- For reverse engineering or driver study, the ABM and Azalia sections are the richest in functional surface area; the RMU/3DLUT section is the main display color-processing block visible here.
