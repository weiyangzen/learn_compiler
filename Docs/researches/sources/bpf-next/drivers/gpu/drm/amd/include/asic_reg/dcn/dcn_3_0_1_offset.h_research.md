# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h/chunk-e6bbf96d4c64-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h/chunk-e6bbf96d4c64-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h/chunk-e6bbf96d4c64-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h/chunk-e6bbf96d4c64-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h/chunk-e6bbf96d4c64-00005-of-00006_research.md` |
| 6 | 1310720-1336648 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h/chunk-e6bbf96d4c64-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e6bbf96d4c64-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`

**Purpose**  
Partial view of a generated register-offset header for AMD DCN 3.0.1 display hardware. It defines `#define` macros mapping symbolic MMIO register names to word offsets plus a companion `*_BASE_IDX` selector. There is no executable logic here; the file is a hardware address map.

**Important symbols / configuration structure**  
Macros are organized by `addressBlock` comments, which are the main structure to study.

Key visible block families:
- `dce_dc_mmhubbub_vga_dispdec`: legacy VGA decode/render registers such as `mmVGA_RENDER_CONTROL`, `mmVGA_MEMORY_BASE_ADDRESS`, `mmD1VGA_CONTROL` through `mmD6VGA_CONTROL`.
- `dce_dc_dccg_*`: display clock generation registers such as `mmDP_DTO*`, `mmOTG*_PIXEL_RATE_CNTL`, `mmDPPCLK*_DTO_PARAM`, `mmDISPCLK_FREQ_CHANGE_CNTL`, `mmDENTIST_DISPCLK_CNTL`.
- `dce_dc_dmu_*` / `dmcub` / `dmcu`: microcontroller, power-gating, interrupt, mailbox, timer, and firmware-memory windows, e.g. `mmDMCU_CTRL`, `mmDMCUB_REGION*`, `mmDMCUB_INBOX*`, `mmDMCUB_OUTBOX*`, `mmDOMAIN*_PG_*`.
- `dce_dc_hda_*` / Azalia: HDA controller, streams, endpoints, DTO, CRC, codec root/endpoint/input-endpoint registers such as `mmAZALIA_AUDIO_DTO`, `mmAZF0STREAM*`, `mmAZF0ENDPOINT*`.
- `dce_dc_mmhubbub_*` and `dce_dc_dchubbub_*`: writeback/MM hub and display hubbub memory arbitration, warmup, VM, watermark, CRC, timeout, and retention-path registers, e.g. `mmMMHUBBUB_WARMUP_*`, `mmDCHUBBUB_ARB_*`, `mmDCN_VM_CONTEXT*`.
- Per-pipe replicated display blocks: `HUBP0/1/2_*`, `HUBPREQ0/1_*`, `HUBPRET0/1_*`, `CURSOR0_0/0_1_*`. These show the repeated pipeline layout for multiple display planes.

Notable patterns:
- Many names share the same numeric offset but have different aliases, e.g. `mmCORB_CONTROL`, `mmCORB_STATUS`, `mmCORB_SIZE` all at `0x0001`; interpretation depends on access semantics/bitfields.
- `*_BASE_IDX` varies (`0`, `1`, `2`), so consumers must combine offset plus correct base table/instance.
- Register families are heavily replicated by instance number rather than abstracted in C.

**Dependencies**  
This header depends only on the C preprocessor. Its practical consumers are MMIO programming code that already knows:
- which base address table corresponds to each `BASE_IDX`,
- which IP block instance is being targeted,
- which bitfield/mask definitions apply to each register name.

This file alone is insufficient to program hardware safely because it provides offsets only, not field encodings or access ordering.

**Integration role**  
This is low-level ABI-like data for the AMD DRM display stack. Driver code uses these macros to issue reads/writes into DCN blocks for:
- display clock setup,
- plane/surface programming,
- VM aperture configuration,
- hub arbitration and watermark tuning,
- audio transport setup,
- microcontroller mailbox/firmware coordination,
- cursor/writeback/interrupt control.

Because these constants encode the hardware contract, they are foundational for any display bring-up or ASIC-specific path.

**Risks / maintenance concerns**  
- Alias collisions are easy to misuse: identical offsets with different symbolic names rely on surrounding access context.
- `BASE_IDX` mistakes can silently target the wrong register space.
- Replicated per-pipe definitions (`HUBP0`, `HUBP1`, `HUBP2`, etc.) invite copy/paste bugs in consuming code.
- This chunk is truncated mid-`HUBP2` section, so it is not a complete view of the file.
- As generated hardware-description data, edits should be treated cautiously; manual divergence from matching mask/shift headers would be dangerous.

**Study notes**  
Start by reading this file as a block map, not as individual registers. The most useful study grouping from this chunk is:
1. clocking (`DCCG`),
2. memory/arb/VM (`MMHUBBUB`, `DCHUBBUB`, `DCN_VM_CONTEXT*`),
3. plane programming (`HUBP*`, `HUBPREQ*`, `HUBPRET*`, `CURSOR*`),
4. firmware/control processors (`DMCU`, `DMCUB`, `DMU`),
5. audio (`AZALIA`, `AZF0STREAM*`, codec endpoint/root blocks).

For reverse-mapping driver behavior, the replicated pipe blocks and the VM/arbitration sections are likely the highest-value areas in this chunk.

### Chunk 2: `chunk-e6bbf96d4c64-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`

This chunk is a generated register-offset map for AMD DCN 3.0.1 display hardware. It does not contain executable logic; it defines `#define` macros mapping symbolic register names to MMIO offsets, grouped by hardware block via `// addressBlock:` comments and per-instance `*_BASE_IDX` tags.

Purpose and visible structure:
- The file encodes register layouts for display pipeline blocks, especially HUBP/HUBPREQ/HUBPRET/CURSOR/perfmon for instances `2` and `3`, then DPP pipelines `0`, `1`, and the start of `2`.
- Register families are clearly repeated per hardware instance, e.g. `mmHUBPREQ2_*` vs `mmHUBPREQ3_*`, `mmDPP_TOP0_*` / `1` / `2`, `mmCM0_*` / `1` / `2`.
- `addressBlock` comments plus `base address` annotations show the logical register-bank partitioning consumers must respect.

Important symbols/configuration visible here:
- HUBP/HUBPREQ/HUBPRET blocks:
  - `mmHUBP[23]_DCSURF_*`, `mmHUBP[23]_DCHUBP_*`, `mmHUBP[23]_HUBP_CLK_CNTL`, `mmHUBP[23]_HUBPREQ_DEBUG*`.
  - `mmHUBPREQ[23]_*` covers surface pitch, primary/secondary/meta surface addresses, flip control, in-use tracking, VM aperture/TLB control, TTU/QoS tuning, prefetch/vblank/flip timing parameters, cursor settings, and memory power control.
  - `mmHUBPRET[23]_*` exposes read-line and interrupt/status control for the prefetch return path.
- Cursor blocks:
  - `mmCURSOR0_[23]_*` define cursor surface address, size, position, hotspot, stereo control, DMDATA controls, and memory power state.
- Perfmon blocks:
  - `mmDC_PERFMON8_*`, `9_*`, `10_*`, `11_*` define per-block counter/control/status registers.
- DPP blocks:
  - `mmDPP_TOP[0-2]_*` for top-level DPP control/reset/CRC.
  - `mmCNVC_CFG[0-2]_*` and `mmCNVC_CUR[0-2]_*` for format conversion, pre-CSC, keying, alpha, cursor color.
  - `mmDSCL[0-2]_*` for scaler coefficients, ratios, recout, LB/OBUF, and memory power.
  - `mmCM[0-2]_*` for color management: post-CSC, gamut remap, gamma correction, blend gamma, HDR multiplier, shaper LUTs, 3D LUTs, and debug access.
- Nearly every symbol has a paired `*_BASE_IDX` macro, and every visible one is `2` in this chunk. That suggests a uniform register-routing index for this ASIC generation/region.

Dependencies and integration role:
- This header is a low-level ABI-like contract between driver code and hardware programming sequences. Other code will use these offsets to issue register reads/writes; this file alone does not define bitfields or semantics.
- The repeated naming scheme is the main integration affordance: driver code can often template per-pipe/per-block programming by switching instance-numbered macros.
- `base address` comments are documentation only in this chunk, but they are important for validating instance replication and spotting block boundaries.

Risks and caveats:
- This is a partial chunk: it starts mid-define (`N_C_BASE_IDX 2`) and ends mid-symbol (`mmCM2_CM_SHAPER_RAMA_REGION_12_13`), so any completeness assumptions would be unsafe.
- Because the file is macro-only, the main failure mode is using the wrong instance/block offset; errors would silently program the wrong hardware register.
- Large repeated tables are prone to generation or copy mistakes, so neighboring instance alignment is worth diffing when debugging.
- Address comments and macro values must stay synchronized with the matching ASIC revision; these definitions are effectively hardware-version-specific.

Study notes:
- Read this as a hardware map, not as logic. Start from block families (`HUBPREQ`, `DSCL`, `CM`) and compare the instance-numbered replicas.
- The `CM*` regions are especially dense and likely back color pipelines with LUT-heavy programming flows.
- For practical use, pair this header mentally with three missing layers: register field masks/shifts, register access helpers, and higher-level pipe programming code.

### Chunk 3: `chunk-e6bbf96d4c64-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`

This chunk is a hardware register-offset table for AMD DCN 3.0.1 display blocks. It contains `#define` macros mapping symbolic register names to MMIO offsets, plus matching `..._BASE_IDX` macros, and is clearly data-only infrastructure rather than executable logic. The visible portion spans late DPP2 color-management registers, then large DPP3, OPP/OPTC, DIO, AUX, and DIG0 register ranges.

Purpose and important symbols:
- Naming follows `mm<block><instance>_<register>`; e.g. `mmCM3_CM_GAMCOR_LUT_DATA`, `mmOTG0_OTG_H_TOTAL`, `mmDP_AUX1_AUX_CONTROL`.
- Each register also has a `..._BASE_IDX` companion, always `2` in this slice, which callers likely combine with block base tables or register-address helpers.
- `addressBlock` and `base address` comments segment the file into hardware IP blocks, which is the main structural guide for reading it.
- Major visible families:
  - `CM2_*`: end of DPP2 color pipeline, including shaper RAM A/B, `CM_3DLUT_*`, memory power, test/debug.
  - `DPP_TOP3_*`, `CNVC_CFG3_*`, `CNVC_CUR3_*`, `DSCL3_*`, `CM3_*`: DPP3 top control, format conversion, cursor, scaler, and full color-management path. `CM3_*` is especially dense: post CSC, gamut remap, gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), shaper, and 3D LUT programming.
  - `DC_PERFMON12/13/14/15/16_*`: per-block performance monitor registers.
  - `FMT0..3_*`, `DPG0..3_*`, `OPPBUF0..3_*`, `OPP_PIPE*`, `OPP_PIPE_CRC*`: output pixel processor formatting, test-pattern generation, buffers, pipe control, and CRC capture for four instances.
  - `ODM0..3_*`, `OTG0..3_*`, `OPTC_*`: output timing generator and output data merger programming, including timing totals, syncs, CRC windows, stereo, DRR, GSL, double-buffer/update locks, and memory power controls.
  - `DC_I2C_*`, `HPD0..3_*`, `DP_AUX0..3_*`, `DIO_*`: display I/O sideband/control registers for DDC/I2C, hotplug detect, DisplayPort AUX, scratch/power/clock management.
  - `VPG0_*`, `AFMT0_*`, `DME0_*`, `DIG0_*`: video packet generator, audio formatter, metadata engine, and digital output/HDMI packetization controls.

Dependencies and integration role:
- This header depends on companion register-field headers elsewhere in the AMD display stack: offsets alone are not enough without masks/shifts and MMIO access helpers.
- Driver code in DCN pipe/resource/color/output programming paths will include this file to translate high-level display configuration into exact ASIC register writes.
- It is ABI-adjacent to hardware/firmware: these constants must match the silicon register map exactly, so even small mistakes become hard hardware-facing bugs.

Risks:
- Very high copy/paste risk across instances (`0..3`, `A/B`, `R/G/B`) because names differ only slightly.
- Mixing related tables is easy: `CM*_GAMCOR_*`, `CM*_BLNDGAM_*`, `CM*_SHAPER_*`, and `CM*_3DLUT_*` are separate stages with similar register patterns.
- `BASE_IDX` being uniform in this chunk may tempt incorrect assumptions elsewhere; code should not hardcode that pattern unless the whole family guarantees it.
- This is only a partial view: the chunk starts mid-definition and ends mid-`DIG0_HDMI_GENERIC_PACKET_*`, so completeness of any block should not be assumed from this excerpt.

Study notes:
- Read by block comment boundaries, not linearly; each `addressBlock` is effectively a miniature register bank.
- The DPP3 `CM3_*` region is the most semantically rich part of this chunk and outlines the display color pipeline order: CSC/remap -> gamma/blend gamma -> shaper -> 3D LUT.
- The repeated instance layouts (`FMTn`, `DPGn`, `OTGn`, `AUXn`, `HPDn`) suggest code generation or templated hardware descriptions; manual maintenance here would be fragile.
- For reverse mapping driver behavior, first identify the hardware block prefix in C code, then use this header only to locate the register number.

### Chunk 4: `chunk-e6bbf96d4c64-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`

This chunk is a generated register-offset map for DCN 3.0.1 display hardware. It contains only preprocessor constants, pairing `mm...` register offsets with `..._BASE_IDX` selectors, plus `// addressBlock` and `// base address` comments that group registers by hardware IP block. The visible region covers display output, link, compression, writeback, virtualization, and composition blocks rather than core logic.

Important symbols and layout:
- Digital output blocks repeat per instance: `DIG0` through `DIG3` expose HDMI/TMDS/audio-facing registers such as `mmDIGx_HDMI_CONTROL`, `mmDIGx_HDMI_GENERIC_PACKET_CONTROL*`, `mmDIGx_HDMI_ACR_*`, `mmDIGx_TMDS_*`, `mmDIGx_DIG_LANE_ENABLE`, and `mmDIGx_FORCE_DIG_DISABLE`.
- DisplayPort blocks repeat per link: `DP0` through `DP3` define link/stream/training/secondary-packet state via `mmDPx_DP_LINK_CNTL`, `mmDPx_DP_PIXEL_FORMAT`, `mmDPx_DP_DPHY_*`, `mmDPx_DP_SEC_*`, `mmDPx_DP_MSE_*`, `mmDPx_DP_DSC_*`, `mmDPx_DP_ALPM_CNTL`, and `mmDPx_DP_GSP*`.
- Packet/audio side blocks are per-DIG companions: `VPG1..3`, `AFMT1..3`, `DME1..3`. They cover generic packet memory access, audio infoframes/60958 payloads, CRC, and DME control.
- DCIO/global display I/O blocks define platform-facing plumbing: `mmDCIO_CLOCK_CNTL`, `mmUNIPHY[A-D]_LINK_CNTL`, panel power sequencing (`mmPANEL_PWRSEQ*`), backlight PWM (`mmBL_PWM*`), GPIO/DDC/HPD/AUX controls (`mmDC_GPIO_*`, `mmPHY_AUX_CNTL`), and large `UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` ranges.
- DSC blocks (`DSC_TOP0..2`, `DSCCIF0..2`, `DSCC0..2`) include enable/debug/config plus dense `DSCC*_PPS_CONFIG0..22` and error/fullness counters, matching display stream compression programming needs.
- Monitoring and post-processing appear via `DC_PERFMON17..20`, writeback `DWB_*`, color/gamut/OGAM writeback pipeline registers, `DCHVM_*`, and MPC compositor `MPCC0..3` plus `MPCC_OGAM0`.
- `BASE_IDX` is mostly `2` here, but the MPC/OGAM region uses `3`, implying these macros are meant to be combined with per-bank base tables rather than treated as flat MMIO addresses.

Dependencies and integration role:
- This header depends only on the C preprocessor, but operationally it is tied to AMD display driver code that performs register reads/writes using these symbolic offsets.
- The repeated naming scheme is the real contract: code can template over link/pipe instances by swapping block prefixes while keeping identical register semantics.
- The `addressBlock` comments are useful for correlating software programming sequences with hardware documentation or register-dump tooling.

Risks:
- These are raw hardware constants; any mismatch with silicon stepping or with companion bitfield headers would silently program the wrong register.
- Repetition across `DIGx`/`DPx`/`DSCCx` makes copy-paste or instance-selection bugs easy in consumers.
- The many `RESERVED*` UNIPHY entries suggest autogenerated completeness; consumers should not assume reserved registers are safe to touch.
- Since this is only a chunk, register families may be incomplete here; do not infer total instance count or full block coverage from this slice alone.

Study notes:
- Read this file as an address dictionary, not as behavior. Behavior lives in the driver code and in matching shift/mask headers.
- The most important patterns in this chunk are the per-instance replication and the protocol grouping: HDMI/TMDS under `DIGx`, DP transport under `DPx`, DSC under `DSCCx`, platform pins/power under `DCIO`, and composition/writeback under `MPCC`/`DWB`.
- For reverse-mapping a register write in driver code, first identify the prefix (`DIG`, `DP`, `DSCC`, `DCIO`, `DWB`, `MPCC`), then the instance number, then the matching `BASE_IDX`.

### Chunk 5: `chunk-e6bbf96d4c64-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`

This chunk is a pure register-offset map for DCN 3.0.1 display/audio hardware. It contains no executable logic: the file’s role is to bind symbolic names to fixed MMIO or indirect-index addresses, so driver code can program hardware blocks without hardcoding literals. The repeated `// addressBlock:` comments and `base address:` annotations show the hardware/IP partitioning the generator used.

Important symbol families visible here:
- `mmMPCC_OGAM{0..3}_*`: per-MPCC output gamma/LUT/gamut-remap register banks. Each instance exposes LUT access (`*_LUT_INDEX`, `*_LUT_DATA`, `*_LUT_CONTROL`), piecewise curve control (`RAMA_*`, `RAMB_*`, `REGION_*`), and gamut-remap matrix programming (`*_GAMUT_REMAP_*`).
- `mmMPC_*`: global Multi-Plane Compositor control/status. Visible subsets cover clock/reset/CRC/perf/status (`mmMPC_CLOCK_CONTROL`, `mmMPC_CRC_*`, `mmMPC_DPP_PENDING_STATUS`), output mux and CSC programming (`mmMPC_OUT{0..3}_MUX`, `*_DENORM_*`, `*_CSC_*`), and RMU/shaper/3D LUT programming (`mmMPC_RMU*_*`, `*_3DLUT_*`).
- `mmDC_PERFMON21_*`: display perfmon counter/control registers.
- `mmABM{0..3}_*`: per-output adaptive backlight management registers, including PWM levels, histogram/light statistics, sample rates, and lock/status controls.
- `ix*` families: indirect-index register spaces for VGA sequencer/CRTC/graphics/attribute blocks, Azalia codec/pin/root/stream/endpoint registers, audio descriptors, and sink info.

Dependencies and integration role:
- This header depends on matching field-definition headers elsewhere in the register set; offsets alone are only half of the programming interface.
- Driver code that performs register reads/writes will use these macros as address constants for MMIO or indexed-register access.
- The strong replication pattern across instances (`OGAM0..3`, `ABM0..3`, `AZF0STREAM0..15`, `AZF0ENDPOINT0..7`) indicates code can often be table-driven or instance-parameterized.

Notable configuration/structure details:
- Nearly every `mm*` symbol is paired with `*_BASE_IDX`, and the visible value is consistently `3`; that likely selects a register aperture/index group used by shared access helpers.
- `mm` prefixes denote direct register offsets; `ix` prefixes denote index-port style register IDs.
- Address blocks are contiguous and regular, which is a sign this file is generator-produced from hardware descriptions.

Risks:
- Correctness is entirely data-driven: any wrong offset, wrong replication stride, or stale generated value causes silent hardware misprogramming.
- These repeated families are especially vulnerable to generation drift or copy errors because names differ only by instance/channel/component suffixes.
- This chunk is partial and ends mid-definition in `ixAZF0ENDPOINT7_*`, so downstream relationships outside the visible range cannot be validated from this prompt alone.

Study notes:
- Read this as a hardware map, not as logic.
- Start from block families: OGAM/color pipeline, MPC composition/output CSC, RMU shaper/3D LUT, ABM backlight, then Azalia audio.
- When tracing driver behavior, pair an offset macro from this file with its bitfield/mask definitions and the code path that writes it.

### Chunk 6: `chunk-e6bbf96d4c64-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`

This chunk is a generated-style register-offset table for AMD DCN 3.0.1 audio-related blocks. It contains only `#define` constants mapping symbolic Azalia/HD-audio endpoint register names to 16-bit indirect offsets; there is no executable logic here.

Important symbols visible in this slice:
- Tail of `AZF0ENDPOINT7` output-pin definitions, including audio descriptors `7` through `13`, sink-info slots `0` through `8`, hot-plug and unsolicited-response controls, configuration-default response, channel/multichannel mode, codec CS override slots `0` through `8`, LPIB snapshot/timer registers, coding-type and format-changed state, wireless-display/keepalive fields, and audio enable/interrupt status registers.
- Eight repeated input endpoint blocks, `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`, each under an `addressBlock` comment with `base address: 0x0`.
- Each input endpoint exposes the same register layout: converter capabilities/format/stream-ID/digital-converter controls (`0x0001`-`0x0006`), input pin capabilities and pin-control registers (`0x0020`+), channel allocation (`0x0053`), hot-plug/config/LPIB registers (`0x0054`-`0x0066`), and input status/infoframe (`0x0067`-`0x0068`).

Dependencies and integration role:
- This header depends only on the C preprocessor.
- Its role is ABI-stable symbolic naming for hardware register access elsewhere in the DRM AMD driver stack. The repeated endpoint numbering indicates consumers can program multiple homogeneous audio endpoints by selecting the matching symbol set.

Risks:
- Because the file is a flat macro table, the main failure mode is using the wrong endpoint namespace or wrong offset family rather than algorithmic bugs.
- Repetition across endpoint `0..7` makes copy/paste mistakes hard to spot during review.
- `base address: 0x0` in every block implies these are relative offsets within some separately selected indirect register space; using them as absolute MMIO addresses would be incorrect.

Study notes:
- Treat the names as structured data: `INPUTENDPOINTn` vs `ENDPOINT7`, then converter vs pin-control sub-block, then the specific capability/status field.
- The near-identical input endpoint blocks suggest hardware symmetry; when reading driver code, look for loops or tables over endpoint index rather than per-endpoint special cases.
- `LPIB`, `INFOFRAME`, `HBR`, `HOT_PLUG_CONTROL`, and unsolicited-response symbols are the most integration-relevant markers in this chunk because they imply runtime status reporting and event handling, not just static capability discovery.
