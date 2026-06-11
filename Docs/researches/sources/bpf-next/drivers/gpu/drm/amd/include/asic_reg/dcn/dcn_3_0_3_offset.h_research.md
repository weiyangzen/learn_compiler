# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h/chunk-06a825d33838-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h/chunk-06a825d33838-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h/chunk-06a825d33838-00003-of-00004_research.md` |
| 4 | 786432-844138 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h/chunk-06a825d33838-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-06a825d33838-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h` (chunk 1/4)

**Purpose**  
ASIC-specific register offset map for AMD DCN 3.0.3 display hardware. The file is purely preprocessor data: `mm...` macros define register offsets, and paired `..._BASE_IDX` macros identify which register base window/IP block the offset belongs to.

**Important symbols/configuration**  
The file is organized by `addressBlock` comments, which are the main structure to study. Visible blocks include:
- Legacy/VGA and MMHUBBUB/VGA interface registers: `mmVGA_*`, `mmD1VGA_CONTROL`...`mmD6VGA_CONTROL`, `mmVGA_SOURCE_SELECT`.
- Display clock generation / DCCG / DTO / PLL control: `mmPHYPLLA_PIXCLK_RESYNC_CNTL`, `mmDP_DTO*`, `mmDCCG_*`, `mmDISPCLK_*`, `mmDPPCLK*`, `mmDSCCLK*`, `mmDENTIST_DISPCLK_CNTL`.
- Perfmon instances across multiple IPs: `mmDC_PERFMON0_*` through `mmDC_PERFMON6_*`.
- DMU / DMCU / DMCUB control and mailbox regions: `mmDMCU_*`, `mmMASTER_COMM_*`, `mmSLAVE_COMM_*`, `mmDMCUB_REGION*`, `mmDMCUB_INBOX*`, `mmDMCUB_OUTBOX*`, `mmDMCUB_SCRATCH*`, `mmDMCUB_INTERRUPT_*`.
- Writeback / MCIF / MMHUBBUB: `mmMCIF_WB_*`, `mmMMHUBBUB_*`, `mmWBIF*`.
- HDA/Azalia audio codec/controller blocks: `mmAZF0STREAM*`, `mmAZF0ENDPOINT*`, `mmAZALIA_*`, `mmAZ_CLOCK_CNTL`, codec root/input endpoint registers.
- DCHUBBUB / VM / arbitration: `mmDCHUBBUB_*`, `mmDCN_VM_*`, watermark and timeout controls, VM context registers `0..15`.
- HUBP/HUBPREQ/HUBPRET/CURSOR for display pipes 0 and 1: `mmHUBP0_*`, `mmHUBPREQ0_*`, `mmHUBPRET0_*`, `mmCURSOR0_0_*`, and the corresponding `1` variants.
- DPP0 pipeline programming: `mmDPP_TOP0_*`, `mmCNVC_CFG0_*`, `mmCNVC_CUR0_*`, `mmDSCL0_*`, `mmCM0_*` (chunk ends mid-block).

A repeated pattern is:
- `#define mmREGISTER_NAME 0x....`
- `#define mmREGISTER_NAME_BASE_IDX N`

`BASE_IDX` values vary by block (`0`, `1`, `2`) and are essential context, not metadata to ignore.

**Dependencies**  
Visible dependencies are minimal because this is a standalone header. Practical dependencies are implicit:
- Driver code must already know how to combine `mm...` offsets with the correct base selected by `..._BASE_IDX`.
- These offsets are only meaningful alongside companion register-field definitions and MMIO access helpers, which are not shown in this chunk.

**Integration role**  
This header is a hardware ABI layer between display-driver logic and DCN 3.0.3 register programming. It provides the canonical numeric offsets that other code can use to:
- program clocks and DTOs,
- configure VM contexts and memory clients,
- manage HUBP/DPP pipeline state,
- access DMCU/DMCUB firmware/mailbox registers,
- configure audio/display sideband blocks.

Because the names encode the IP block and instance (`HUBP0`, `HUBP1`, `DPP0`, `OTG0`...`OTG5`), the file also acts as a topology map for the display engine.

**Risks**  
- Many names intentionally alias the same numeric offset in legacy/VGA space, e.g. `mmCRTC8_IDX` and `mmCRTC8_DATA`, or several `mmGEN*`/`mmATTR*` names sharing one address. Code must use the semantic name for the access pattern, not assume one name per address.
- `BASE_IDX` mismatches would silently target the wrong IP base.
- This looks machine-generated; correctness is all-or-nothing, and review should focus on generation provenance rather than hand-edit quality.
- There are minor formatting anomalies (`mmHUBP0_HUBPREQ_DEBUG_DB`, `mmHUBP0_HUBPREQ_DEBUG`) that do not change semantics but are signals not to hand-edit this file casually.
- The chunk is partial and ends inside the `mmCM0_*` color-management block, so any study of DPP color pipeline needs later chunks too.

**Study notes**  
- Read by `addressBlock`, not alphabetically; the comments define the real subsystem boundaries.
- Treat instance families as templates: `HUBP0_*` vs `HUBP1_*`, `HUBPREQ0_*` vs `HUBPREQ1_*`, `OTG0..5`, `STREAM0..15`.
- Separate “control path” blocks from “data path” blocks:
  - control/clock/firmware: `DCCG`, `DMU`, `DMCU`, `DMCUB`
  - memory/fetch/VM: `MMHUBBUB`, `DCHUBBUB`, `HUBP*`, `HUBPREQ*`
  - pixel processing: `DPP_TOP0`, `CNVC`, `DSCL`, `CM`
  - audio: `AZALIA`/`AZF0*`
- If using this for reverse lookup, the most informative names in this chunk are the VM context registers, HUBP surface/flip registers, DMCUB mailbox/scratch registers, and DCCG DTO/clock registers.

### Chunk 2: `chunk-06a825d33838-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`

This chunk is a generated register-offset table for AMD DCN 3.0.3 display hardware. It contains only `#define` macros mapping symbolic register names to MMIO offsets, plus repeated `*_BASE_IDX` selectors. The visible portion covers later display-pipeline blocks: color-management (`CM0`, `CM1`), DPP/DPP-top/CNVC/DSCL, output formatting and test generation (`FMT*`, `DPG*`, `OPP*`), timing/output controllers (`ODM*`, `OTG*`, `OPTC*`), display I/O (`DC_I2C`, `HPD*`, `DP_AUX*`), and digital output/packet/audio/DP link blocks (`VPG*`, `AFMT*`, `DME*`, `DIG*`, `DP*`).

Important symbols are the register-name families and their regular per-instance duplication. `mmCM0_*` and `mmCM1_*` expose large color pipelines: post-CSC/gamut remap, gamma correction, blend gamma, shaper LUTs, 3D LUTs, HDR/shaper power control, and debug indices. `mmDPP_TOP1_*`, `mmCNVC_CFG1_*`, `mmCNVC_CUR1_*`, and `mmDSCL1_*` define DPP1 front-end control, format conversion, cursor, and scaler registers. `mmFMT0/1_*`, `mmDPG0/1_*`, `mmOPPBUF*_*`, `mmOPP_PIPE*_*`, and `mmOPP_PIPE_CRC*_*` define output-pipe formatting, test/ramp generation, buffering, and CRC hooks. `mmOTG0_*` and `mmOTG1_*` are especially dense and look central for timing generation: totals, blank/sync windows, interrupts, CRC windows, stereo/3D, DRR, DSC start, double buffering, and update locks. `mmDP0_*`, `mmDP_AUX0/1_*`, `mmDIG0/1_*`, `mmAFMT0/1_*`, and `mmVPG0/1_*` cover DisplayPort link/secondary-data programming, AUX transactions, HDMI packets/infoframes, audio transport, and generic packet insertion. `*_BASE_IDX` is almost always `2` in this chunk, suggesting these offsets are indexed through a shared register-base table elsewhere.

Dependencies and integration role are low-level and hardware-facing: this header is meant to be included by driver code that performs register reads/writes using these symbolic offsets. The `// addressBlock:` and `// base address:` comments partition the file into hardware IP blocks and instance-local base regions, which is useful when correlating register programming code to a specific pipeline stage. This file is effectively ABI-like for the driver/ASIC boundary: the numeric values are the contract.

Risks are mostly maintenance and correctness risks. The file is highly repetitive, instance-numbered, and likely machine-generated, so hand edits would be error-prone. Small naming or offset mistakes would silently retarget MMIO to the wrong hardware register. The chunk begins mid-definition and ends mid-definition, so nearby context such as include guards, generation provenance, or related mask/shift headers is not visible here. Study notes: read by block rather than linearly; compare `0` vs `1` instances to understand replication patterns; and pair this file with any corresponding `*_sh_mask.h` or call sites that use `REG_SET`/`RREG/WREG`-style accessors to see how these offsets are consumed.

### Chunk 3: `chunk-06a825d33838-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`

This chunk is a generated-style MMIO register offset catalog for AMD DCN 3.0.3 display hardware. It does not implement logic; it defines numeric addresses and bank selectors used by low-level display, audio, and legacy VGA programming paths. The chunk begins mid-file, so coverage here is partial.

Purpose:
- Provides `#define` constants for register offsets (`mm...`) and indexed register IDs (`ix...`).
- Groups registers by hardware `addressBlock` comments and per-block `base address`.
- Pairs nearly every register with a `_BASE_IDX` constant, indicating which register aperture/index bank the offset belongs to.

Important symbols/configuration:
- Naming pattern is the main API: `mm<block>_<reg>` for direct MMIO-style registers, `ix<block>` for indexed register spaces.
- Repeated functional groups are visible:
  - `DIG1_*`, `DP1_*`: digital output / DisplayPort link, timing, PHY training, MSA, sideband/secondary packet, DSC, ALPM, GSP controls.
  - `DCIO_*`, `UNIPHY*`, `DC_GPIO_*`, `PHY_AUX_CNTL`: display IO, PHY routing, AUX/DDC/HPD GPIO, panel power/backlight plumbing.
  - `DSC_TOP*`, `DSCCIF*`, `DSCC*`: Display Stream Compression control, PPS programming, error/status, debug, memory power.
  - `DWB_*`: display writeback enable/update/CRC/overflow/output and gamut/OGAM programming.
  - `MPCC*`, `MPC_*`, `RMU*`: multi-plane composition, output CSC, OGAM/gamut remap, shaper/3D LUT programming, CRC/perfmon.
  - `AFMT2_*`, `VPG2_*`, `DME2_*`, `HPO_*`: HDMI/HPO audio/infoframe/generic packet/memory engine support.
  - `ABM0_*`, `ABM1_*`: adaptive backlight management, histogram/light-sensor style statistics, PWM controls.
  - `mmCORB_*`, `mmRIRB_*`, `ixAZALIA_*`, `ixAZF0*`: HDA/Azalia controller, endpoint, codec, descriptor, CRC, stream, and audio sink info registers.
  - `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: legacy VGA sequencer/CRT/graphics/attribute indexed registers.
- `_BASE_IDX` values vary by subsystem (`2`, `3`, `0`, `1`), so callers must preserve the right bank when forming accesses.

Dependencies:
- This header only supplies offsets/indices; meaningful use requires companion knowledge of register bitfields and hardware accessors, which are not shown in this chunk.
- The `addressBlock` comments and `base address` annotations are important metadata for matching register families to hardware sub-blocks.

Integration role:
- Serves as ABI-like hardware description data inside the display driver stack.
- Centralizes stable numeric register names so higher-level bring-up, link training, color pipeline, writeback, audio, and debug code can target DCN 3.0.3 blocks without hardcoding literals.
- The duplication across instances (`DSC0`/`DSC1`, `ABM0`/`ABM1`, many `AZF0ENDPOINT*` blocks) shows the file is arranged for per-instance programming symmetry.

Risks:
- High sensitivity to wrong register/bank pairing: using the right `mm...` offset with the wrong `_BASE_IDX` would silently hit a different aperture.
- Many blocks are structurally repetitive; copy/paste mistakes in consuming code are easy, especially across instance-numbered registers.
- Some identical numeric offsets map to different symbolic names in indexed interfaces (`CORB_*`, `RIRB_*` groups); that is likely aliasing, but readers must not assume unique offset-to-symbol mapping.
- Because this is a partial chunk, any conclusions about full file coverage or missing instances would be unsafe.

Study notes:
- Read this file as a hardware namespace map, not executable code.
- Start from `addressBlock` boundaries; each block corresponds to one functional unit.
- Track repeated suffix families like `_CONTROL`, `_STATUS`, `_CNTL`, `_LUT_*`, `_PPS_CONFIG*`, `_CRC_*`, `_PERFMON*` to understand expected programming sequences.
- For reverse mapping, instance prefixes (`DP1`, `DSCC0`, `MPCC1`, `ABM1`, `AZF0ENDPOINT3`) are more informative than raw addresses.

### Chunk 4: `chunk-06a825d33838-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`

This chunk is the tail of a generated-style register offset header for DCN 3.0.3 AMD display/audio hardware. It exposes numeric register indices as `#define` macros for Azalia audio endpoint blocks, with no executable logic. The visible portion finishes output endpoints `3` through `7`, defines input endpoints `0` through `7`, and closes the header with `#endif`.

Important symbols are the repeated macro families:
- Output endpoint macros: `ixAZF0ENDPOINT{3..7}_...`
- Input endpoint macros: `ixAZF0INPUTENDPOINT{0..7}_...`

Within each output endpoint block, the same register layout is repeated:
- Converter capability/control: `...AUDIO_WIDGET_CAPABILITIES`, `...CONVERTER_FORMAT`, `...CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`, `...SUPPORTED_SIZE_RATES`
- Audio descriptor table: `...AUDIO_DESCRIPTOR0` through `...AUDIO_DESCRIPTOR13`
- Sink/reporting state: `...SINK_INFO0` through `...SINK_INFO8`, `...RESPONSE_LIPSYNC`, `...RESPONSE_HBR`
- Link/control/status: `...HOT_PLUG_CONTROL`, `...UNSOLICITED_RESPONSE_FORCE`, `...MULTICHANNEL_ENABLE`, `...MULTICHANNEL_MODE`, `...DIGITAL_OUTPUT_STATUS`, `...FORMAT_CHANGED`
- Per-endpoint overrides/status: `...CODEC_CS_OVERRIDE_0` through `_8`, `...AUDIO_ENABLE_STATUS`, `...AUDIO_ENABLED_INT_STATUS`, `...AUDIO_DISABLED_INT_STATUS`, `...AUDIO_FORMAT_CHANGED_INT_STATUS`

Within each input endpoint block, the layout is smaller but similarly regular:
- Converter capability/control: `...INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, `...CONTROL_CONVERTER_FORMAT`, `...CONTROL_CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`
- Pin control/state: `...INPUT_PIN_PARAMETER_CAPABILITIES`, `...WIDGET_CONTROL`, `...MULTICHANNEL_ENABLE`, `...CHANNEL_ALLOCATION`, `...HOT_PLUG_CONTROL`
- Buffer/status/reporting: `...LPIB`, `...LPIB_TIMER_SNAPSHOT`, `...INPUT_STATUS_CONTROL`, `...INFOFRAME`

Configuration visible in comments is limited but important: each `addressBlock` comment names a distinct endpoint-local register bank and marks `base address: 0x0`. That suggests the numeric values here are per-block offsets, not standalone global MMIO addresses. Integration-wise, this header is meant to be consumed by lower-level DRM/AMDGPU register programming code that selects an endpoint block and then uses these symbolic offsets to read/write hardware registers.

Dependencies in the visible chunk are purely preprocessor-level. There are no structs, enums, or helper macros shown here, so consumers must already know how to map an `ix...` constant to the actual hardware access path. This also implies these constants are tightly coupled to companion register access infrastructure elsewhere in the tree, but that infrastructure is not visible in this prompt.

Main risks:
- These constants are hardware-ABI-critical; a wrong value or wrong endpoint family would program the wrong register with no type safety.
- The heavy repetition across endpoints makes copy/paste or regeneration errors hard to spot in review.
- Output and input endpoint families share similar naming but different register sets, so cross-using them would be easy and dangerous.
- `base address: 0x0` can mislead readers into treating these as absolute addresses if they miss the address-block context.

Study notes:
- Treat this file as a machine-readable register map, not hand-authored logic.
- Learn one endpoint pattern first; the others are mostly replicated namespaces.
- Group registers mentally by function: converter config, pin/widget control, descriptors/infoframes, hotplug/unsolicited response, and status/interrupt reporting.
- Since the chunk ends at `#endif`, this is the file tail; earlier parts likely define the rest of the DCN register map, but nothing beyond this chunk should be assumed.
