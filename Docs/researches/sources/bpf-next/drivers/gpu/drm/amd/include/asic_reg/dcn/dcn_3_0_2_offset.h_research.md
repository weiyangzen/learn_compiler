# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Chunk count: 7

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h/chunk-feb2f6512d86-00001-of-00007_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h/chunk-feb2f6512d86-00002-of-00007_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h/chunk-feb2f6512d86-00003-of-00007_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h/chunk-feb2f6512d86-00004-of-00007_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h/chunk-feb2f6512d86-00005-of-00007_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h/chunk-feb2f6512d86-00006-of-00007_research.md` |
| 7 | 1572864-1644738 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h/chunk-feb2f6512d86-00007-of-00007_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-feb2f6512d86-00001-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

This chunk is a generated MMIO register-offset map for AMD DCN 3.0.2 display hardware. It contains only `#define` constants: symbolic register names like `mmDCCG_GTC_CNTL` and companion `*_BASE_IDX` selectors. The `addressBlock` comments partition the file by hardware IP block, so this header acts as the address dictionary that other DCN register-access code uses when programming clocks, display pipes, hubbub, DMU/DMCU/DMCUB firmware interfaces, HDA/Azalia audio, and VM/page-table state.

Important visible symbol groups:
- Legacy/VGA block: `mmVGA_*`, `mmCRTC8_*`, `mmSEQ8_*`, `mmDAC_*`, `mmATTR*`, `mmGRPH8_*`. Several aliases intentionally share the same numeric offset, which matches indexed VGA register behavior.
- DCCG/clocking: `mmPHYPLL*`, `mmDP_DTO*`, `mmDSCCLK*`, `mmDPPCLK*`, `mmOTG*_PIXEL_RATE_CNTL`, `mmDENTIST_DISPCLK_CNTL`, `mmDCCG_*`. These are central for display/audio DTOs, pixel clock routing, gating, resets, and timing counters.
- Perfmon instances: repeated `mmDC_PERFMON{0..7}_*` sets show a templated per-block performance-counter interface.
- Power/firmware/control microcontrollers: `mmDOMAIN*_PG_*`, `mmDMCU_*`, `mmDMCUB_*`, `mmDMU_*`, interrupt destination/status registers. The DMCUB region/inbox/outbox/timer/scratch registers are especially ABI-sensitive because they back host-to-firmware communication.
- Memory/writeback/hubbub: `mmMCIF_WB_*`, `mmMMHUBBUB_*`, `mmDCHUBBUB_*`, `mmDCN_VM_*`. These cover buffering, warmup, watermarking, arbitration, timeout detection, framebuffer location, and per-context VM page-table programming.
- Display pipes: repeated `mmHUBP*`, `mmHUBPREQ*`, `mmHUBPRET*`, `mmCURSOR*` families expose per-pipe surface addresses, tiling, viewport, TTU/prefetch, flip/in-use tracking, cursor buffers, and memory power control.
- Audio/HDA: `mmAZ*`, `mmAZALIA_*`, `mmAZF0STREAM*`, `mmAZF0ENDPOINT*`, `mmAZF0INPUTENDPOINT*` register sets map the display-audio codec/controller interface.

Dependencies and integration role:
- This header depends on companion field-definition headers and the driver’s MMIO access helpers; by itself it provides offsets only, not bit layouts or read/write logic.
- The numeric values and `BASE_IDX` values are part of the hardware programming contract. Driver source for DCN 3.0.2 will include this header to convert symbolic register names into actual register addresses within the correct register aperture/index space.
- The repeated per-instance naming pattern suggests higher-level code can share logic across OTGs, HUBPs, VM contexts, perfmons, and audio streams by substituting the appropriate symbol set.

Risks:
- Alias collisions are intentional in some legacy blocks, so naive tooling that assumes one offset maps to one semantic register will misread the hardware model.
- Using the wrong `*_BASE_IDX` with a correct offset can still target the wrong block/aperture.
- Because this is generated data, manual edits would be fragile and likely lost on regeneration.
- This chunk ends partway through the `HUBP2` area, so any full-pipe replication beyond what is shown should not be assumed from this prompt alone.

Study notes:
- Read this file as a hardware inventory, not executable logic.
- The most important structural cue is the `addressBlock` comment: it tells you which IP block owns each register family.
- Repetition reveals architecture: pipe-local blocks (`HUBP0/1/2`, `HUBPREQ0/1`, cursors), system blocks (`DCCG`, `DCHUBBUB`, `MMHUBBUB`), and firmware/interrupt blocks (`DMCU`, `DMCUB`, `DMU`).
- For practical reverse-mapping, pair these offsets with the corresponding bitfield header and the DCN 3.0.2 driver code that performs the actual register programming.

### Chunk 2: `chunk-feb2f6512d86-00002-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

This chunk is a generated MMIO register-offset map for AMD DCN 3.0.2 display hardware. It contains only `#define` constants, no logic, and serves as the numeric source of truth for register addresses used by display driver code. The visible span covers the end of `HUBP2`, then full/large portions of `HUBP3`-`HUBP5`, plus `DPP0`-`DPP2` blocks. `addressBlock` comments and `base address` annotations segment the register file by hardware sub-block.

Important symbol families:
- `mmHUBP{2..5}_*`: HUBP surface/configuration registers such as `DCSURF_*`, viewport start/dimension, request sizing, clock control, VM/page config, and debug/measurement windows.
- `mmHUBPREQ{2..5}_*`: request-path registers for surface pitch/addressing, meta surfaces, flip/in-use tracking, TTU/QoS, VM aperture/TLB, prefetch, blank/vblank/flip timing parameters, cursor settings, DRQ limits, and memory power control.
- `mmHUBPRET{2..5}_*`: return/read-line control, interrupt, status, and power registers.
- `mmCURSOR0_{2..5}_*`: per-pipe cursor control, address, hotspot, stereo, power, and `DMDATA_*` registers.
- `mmDC_PERFMON{8..12}_*`: per-block performance counter/control registers.
- `mmDPP_TOP{0..2}_*`, `mmCNVC_CFG{0..2}_*`, `mmCNVC_CUR{0..1}_*`, `mmDSCL{0..1}_*`, `mmCM{0..1}_*`: display pipe processing blocks for format conversion, cursor colorization, scaler control, and extensive color-management programming.
- Every register is paired with `*_BASE_IDX`, uniformly `2` in this slice, which is likely used by shared register-access macros/tables to choose the MMIO base window.

Dependencies and integration role:
- This header depends only on the C preprocessor, but semantically depends on matching bitfield/mask headers and register access code elsewhere in the AMD display stack.
- Consumers will use these offsets to program hardware blocks by name instead of raw literals; the consistent suffix patterns (`_HIGH`, `_C`, `_CNTL`, `_STATUS`, `_LUT_*`, `_MEM_PWR_*`) help other code compose register sequences for primary/chroma planes, power gating, LUT uploads, and timing tuning.
- The visible DPP/CM sections expose the programming surface for color transforms: pre-CSC, post-CSC, gamut remap, gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), shaper LUTs, and 3D LUTs.

Risks visible from the chunk:
- This file is highly repetition-heavy and index-sensitive; a single bad offset or misnumbered instance would silently target the wrong hardware register.
- The per-instance naming scheme mixes several axes: block number (`HUBP3`), sub-block (`HUBPREQ3`), and lane/plane variants (`_C`, `_HIGH`), which is easy to misuse in handwritten code.
- Power-control/status registers appear throughout many blocks; incorrect pairing between functional programming and power state sequencing is an obvious integration hazard.
- The chunk is partial: it starts mid-definition and ends truncated at `#defi`, so any study or tooling based only on this excerpt must treat it as incomplete.

Study notes:
- Read this as a register taxonomy, not executable code. The main value is understanding block boundaries and repeated per-pipe layout.
- The most structurally important pattern is replication by pipeline index: the same logical register families recur for `2`, `3`, `4`, `5` on HUBP-side and `0`, `1`, `2` on DPP-side, with different offsets.
- If tracing driver behavior, group accesses by `addressBlock` comment first; that maps much better to hardware function than scanning individual macro names.
- For color/display research, the densest areas in this chunk are `HUBPREQ*` timing/QoS controls and `CM*` LUT/gamut/shaper/3D LUT registers.

### Chunk 3: `chunk-feb2f6512d86-00003-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

Partial generated register-offset header for AMD DCN 3.0.2 display hardware. This chunk is almost entirely `#define` pairs mapping register names to MMIO offsets plus a fixed `*_BASE_IDX 2`, with `// addressBlock` and `// base address` comments grouping registers by hardware block. It is ABI-facing metadata rather than executable logic: driver code will use these constants to address display pipeline registers.

Important visible symbol families:
- `mmCNVC_CFG{2,3,4}_*`: per-DPP conversion/config registers for pixel format, FP bias/scale, color keying, alpha LUT, pre-dealpha, pre-CSC matrices, degamma/realpha.
- `mmCNVC_CUR{2,3,4}_*`: cursor control/color/scale-bias registers.
- `mmDSCL{2,3,4}_*`: scaler setup, tap RAM programming, scale ratios/init, overscan, recout/MPC sizing, line buffer, memory power.
- `mmCM{2,3,4}_*`: color-management pipeline, including post-CSC, gamut remap, gamma correction (`GAMCOR_*`), blend gamma (`BLNDGAM_*`), shaper LUTs, 3D LUTs, HDR multiplier, memory power, debug access.
- `mmDC_PERFMON{13,14,15,16}_*`: performance counter/monitor control and sampled values.
- `mmFMT{0..4}_*`, `mmDPG{0..4}_*`, `mmOPPBUF{0..4}_*`, `mmOPP_PIPE{0..4}_*`, `mmOPP_PIPE_CRC{0..4}_*`: output pixel processor formatting, test-pattern generation, OPP buffering, pipe control, CRC capture.
- `mmDSCRM{0..4}_*`: DSC forwarding configuration.
- `mmODM{0..4}_*`: OPTC input mux/data-format/clock/width/memory config.
- Chunk ends at the start of `mmOTG0_*`, so OTG coverage is incomplete here.

Dependencies and integration role:
- Depends on companion register field headers (masks/shifts) and low-level MMIO access helpers elsewhere in the AMD DRM stack; this file alone provides only addresses.
- Naming shows tight coupling to display pipeline instances: DPP2-4, OPP0-4, ODM0-4, perfmon blocks 13-16. Driver code likely selects one instance and indexes into these register families when programming a pipe.
- `addressBlock` and `base address` comments are useful for correlating logical sub-blocks with hardware layout, but the actual programmable contract here is the macro name to offset mapping.

Risks:
- This is mechanically generated data, so correctness risk is mostly bad generation or stale silicon mappings; a single wrong offset would silently target the wrong register.
- High repetition across instances makes manual edits hazardous.
- `*_BASE_IDX` is uniform in this chunk, so consumers must understand what that index means from other code; it is not explained here.
- The chunk begins mid-token (`ne mmCNVC...`) and ends mid-definition (`mmOTG0_OTG_H_TOTAL_BASE_IDX`), so it is not a complete standalone view.

Study notes:
- Read by block, not linearly: `CNVC -> DSCL -> CM -> PERFMON` forms a DPP/display-pipe programming sequence, while `FMT/DPG/OPP/DSCRM/ODM/OTG` belongs to output formatting/timing.
- The long `CM*` regions are the densest part of this chunk and likely matter most for HDR, gamut, gamma, and LUT programming.
- Instance numbering is informative: this slice mainly covers later display pipelines (`2/3/4`) plus all visible OPP instances (`0..4`).

### Chunk 4: `chunk-feb2f6512d86-00004-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

This chunk is a generated register-offset header for AMD DCN 3.0.2 display hardware. It does not implement logic; it defines MMIO address constants and `*_BASE_IDX` metadata that driver code uses to program display blocks by symbolic name instead of hard-coded addresses.

- **Purpose**
  - Maps register names to offsets for multiple display engine blocks.
  - Encodes repeated per-instance layouts for display pipes, making pipe-local code select `OTG0`/`OTG1`/etc. or `DIG0`/`DIG1`/etc. by macro family.
  - Visible comment markers such as `// addressBlock:` and `// base address:` suggest this file is generated from an ASIC register database.

- **Important symbol families visible in this chunk**
  - `mmOTG{0..4}_*`: timing generator / output timing controller registers. Includes horizontal/vertical totals, blanking, sync, interlace, stereo, snapshot, interrupt, update lock, double-buffer, CRC windows/data, DRR, global sync, master update, DSC start position, and pipe update status.
  - `mmDWB_SOURCE_SELECT`, `mmGSL_SOURCE_SELECT`, `mmOPTC_*`, `mmODM_*`: misc OPTC-wide control and ODM/power/clock registers.
  - `mmDC_PERFMON17_*`, `mmDC_PERFMON18_*`: display performance monitor counters and control/state registers.
  - `mmDC_I2C_*`: display I2C/DDC engine control, arbitration, per-DDC speed/setup, transactions, EDID detect, and read-request interrupt.
  - `mmDIO_*`: scratch, memory power, clock, power-management, soft reset, generic interrupt, HDMI RX status timer.
  - `mmHPD{0..4}_*`: hot-plug-detect interrupt/control/filter registers.
  - `mmDP_AUX{0..4}_*`: DisplayPort AUX channel control, arbitration, software/low-speed data paths, PHY TX/RX controls/status, GTC sync, wake control.
  - `mmVPG{0..2}_*`: video packet generator registers for generic packets, GSP updates, ISRC, MPEG info.
  - `mmAFMT{0..2}_*`: audio formatter registers for audio/VBI/infoframe packet control, IEC 60958 words, ramp, CRC, status, source control, power.
  - `mmDME{0..2}_*`: DME control/memory control.
  - `mmDIG{0..2}_*`: digital frontend/backend, HDMI packet/infoframe/ACR/TMDS, test pattern, CRC, lane enable, force disable.
  - `mmDP{0..2}_*`: DP link/video/DPHY/training/CRC/secondary packet/MSE/MSO/DSC/ALPM/GSP control. The chunk ends partway through `DP2`.

- **Dependencies and integration role**
  - Consumed by lower-level AMDGPU/DC display code that performs MMIO register reads/writes.
  - Likely paired with separate mask/shift headers for bitfields; this file only supplies addresses.
  - The repeated naming conventions are important for shared helper code that switches between instances by macro set or offset tables.
  - Register groups align with the hardware pipeline: timing generation (`OTG`) -> output formatting (`VPG`, `AFMT`, `DIG`) -> link transport (`DP`, `AUX`, `HPD`, `I2C`).

- **Configuration/data patterns worth noting**
  - Every register has a companion `*_BASE_IDX`, uniformly `2` in this chunk; callers may use that in address calculation or register accessor metadata.
  - Per-instance address blocks advance in regular strides:
    - `OTG0` through `OTG4`
    - `HPD0` through `HPD4`
    - `DP_AUX0` through `DP_AUX4`
    - `DIG0` through `DIG2`
    - `DP0` through `DP2`
  - Comments expose logical hardware blocks and block base addresses, which helps map software subsystems to IP blocks.

- **Risks**
  - Because this is data-only, the main risk is misuse: wrong instance family, wrong offset table version, or mixing these offsets with masks/shifts from another DCN generation.
  - The strong repetition makes copy/paste or generation mismatches hard to spot manually.
  - As a partial chunk, it is unsafe to assume completeness of any block family or the full register inventory for the file.
  - ABI/tooling relevance is high: any consumer generating tables, tracing register accesses, or validating MMIO programming must match these exact symbolic offsets.

- **Study notes**
  - Treat this header as an address dictionary, not as behavior documentation.
  - Start from one pipeline family and compare repeated instances; `OTG0` vs `OTG1` clearly shows the replicated register layout.
  - For functional understanding, the most informative visible clusters are:
    - `OTG_*` for scanout timing and update synchronization
    - `DP_*`/`DP_AUX_*` for DisplayPort transport and sideband link management
    - `DIG_*`/`AFMT_*`/`VPG_*` for HDMI/DP packet/audio formatting
    - `HPD_*`/`DC_I2C_*` for connector detection and DDC/EDID access
  - Since the chunk ends inside `mmDP2_*`, any notes about later DP2 registers or higher-numbered DIG/DP blocks would be speculative and should be avoided.

### Chunk 5: `chunk-feb2f6512d86-00005-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

**Purpose:** Partial register-offset map for AMD DCN 3.0.2 display hardware. This chunk is a pure macro table: each hardware register gets an `mm...` offset define plus a matching `..._BASE_IDX`, grouped by `addressBlock` comments and annotated base addresses.

**Important symbols/configuration:** The chunk covers repeated per-instance blocks for display pipes and link outputs:
`VPG3/4/5_*`, `AFMT3/4/5_*`, `DME3/4_*`, `DIG3/4/5_*`, `DP3/4/5_*`, then global display I/O and GPIO/AUX blocks (`DCIO_*`, `DC_GPIO_*`, `PHY_AUX_*`, `AUXI2C_*`), DSC engines and perfmon blocks (`DSC_TOP0-4_*`, `DSCCIF0-4_*`, `DSCC0-4_*`, `DC_PERFMON19-24_*`), writeback (`DWB_*`), and MPC composition blocks (`MPCC0-4_*`, `MPCC_OGAM0/1_*`). The `_BASE_IDX` values are mostly `2` here, but MPC/OGAM entries switch to `3`, so callers must use the correct register base space.

**Dependencies:** This header has no executable logic and depends only on the C preprocessor. In practice, these offsets are meant to be paired with separate field-definition headers and MMIO register access code; the visible file itself does not provide masks, shifts, structs, or helpers.

**Integration role:** It is ABI-adjacent hardware description data for display driver code that programs HDMI/DP links, audio/infoframe packet generators, DSC compression blocks, writeback, GPIO/AUX/DDC plumbing, and MPC blending/gamma stages. The repeated naming/offset patterns across instances show how one driver implementation can target multiple identical hardware blocks by swapping instance-specific register symbols.

**Risks:** Wrong offsets or wrong `BASE_IDX` usage would silently target the wrong hardware block. The repetition across `DIGx/DPx/DSCx/MPCCx` families makes copy/paste mistakes hard to spot. This chunk is also incomplete: it begins mid-definition and ends with a truncated `#de`, so any analysis must treat it as a partial view, not a full register map.

**Study notes:** Read by subsystem family rather than linearly. The clearest structure is:
`DIGx/DPx` for link output and transport,
`VPGx/AFMTx` for packet/audio formatting,
`DCIO/DC_GPIO/PHY_AUX` for external wiring/control,
`DSC*` for compression,
`DWB*` for writeback,
`MPCC*` and `MPCC_OGAM*` for composition/color processing.
The `addressBlock` comments and monotonically increasing offsets are the main clues for hardware module boundaries.

### Chunk 6: `chunk-feb2f6512d86-00006-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

Partial register-offset header for AMD DCN 3.0.2 display hardware. This chunk is declarative only: it assigns numeric offsets to memory-mapped (`mm...`) and indexed/indirect (`ix...`) registers, grouped by `addressBlock` comments that name hardware IP blocks and per-instance base addresses.

**Purpose**
- Defines the software-visible register map for several display/audio sub-blocks.
- Acts as an ASIC-specific hardware contract layer for low-level driver code that reads/writes registers by symbolic name instead of hard-coded literals.
- This chunk starts in the middle of `MPCC_OGAM1` and ends in the middle of `AZF0ENDPOINT1`, so both edge blocks are incomplete in this view.

**Important symbols / configuration patterns**
- `mm...` macros: direct register offsets, almost always paired with `..._BASE_IDX` macros. In this chunk most display-path registers use `BASE_IDX 3`.
- `ix...` macros: indexed register addresses for VGA/Azalia/HDA-style indirect access blocks.
- `addressBlock` comments identify logical IPs and instance-local base addresses, for example:
  - `dce_dc_mpc_mpcc_ogam{2,3,4}_dispdec`: per-pipe output gamma blocks with LUT control/data, piecewise-linear region programming (`RAMA_*`, `RAMB_*`), and gamut remap coefficient matrices (`C11_C12_A` etc.).
  - `dce_dc_mpc_mpc_cfg_dispdec`: MPC global control/status, CRC, pending-status, vupdate lock sets, DWB mux.
  - `dce_dc_mpc_mpc_ocsc_dispdec`: output muxing, denorm/clamp, and per-output CSC matrices for outputs 0..4.
  - `dce_dc_mpc_mpc_rmu_dispdec`: RMU shaper and 3D LUT programming for RMU instances 0..2.
  - `dce_dc_opp_abm{0..4}_dispdec`: adaptive backlight management registers, histogram/light-sensor stats, ACE thresholds, PWM control.
  - HDA/Azalia/VGA blocks: controller/endpoints, codec verb/index spaces, stream stats, legacy VGA sequencer/CRT/graphics/attribute indices.
- Repetition is highly structured:
  - Per-instance duplication (`OGAM2/3/4`, `OUT0..4`, `RMU0..2`, `ABM0..4`, `AZF0STREAM0..15`).
  - Coefficient/register-bank naming encodes matrix elements and LUT segment ranges rather than semantics in code.

**Dependencies**
- Intended to be consumed by ASIC-specific DRM/AMDGPU display code, likely together with companion mask/shift/field-definition headers for the same IP/version.
- Depends on surrounding driver infrastructure for register access primitives; this file itself provides no access logic, validation, or types.

**Integration role**
- Sits at the bottom of the display stack as generated/binary-tooling-relevant data.
- Bridges higher-level color pipeline, MPC, ABM, audio, and perfmon code to exact hardware offsets.
- Because the names map 1:1 to hardware programming guides, they are effectively ABI-like within the driver: any mismatch here propagates directly into wrong register access.

**Risks**
- No type safety or dimensional checks: easy to program the wrong instance or wrong color channel because names differ only by small suffixes.
- `BASE_IDX` comments/macros are metadata only; callers must still select the correct register aperture/base externally.
- Some offsets intentionally alias multiple logical views at the same address, especially in Azalia/HDA blocks (`CORB_*`, `RIRB_*`, immediate command interface). Misunderstanding these overlays can cause incorrect access semantics.
- The dense repeated tables make copy/paste or off-by-one bugs hard to spot when adding per-instance support.
- Since this chunk is partial, any conclusions about full block coverage or instance count should be treated as incomplete.

**Study notes**
- Read by block, not linearly. The `addressBlock` comments are the real structure.
- Treat suffixes as encodings:
  - `RAMA/RAMB`: two register banks for piecewise-linear LUT/curve segments.
  - `REGION_0_1`, `2_3`, ...: packed control for adjacent LUT regions.
  - `C11_C12_A` etc.: packed CSC/gamut-remap matrix coefficients.
  - `OUT0..4`, `RMU0..2`, `ABM0..4`, `STREAM0..15`: hardware instance replication.
- For reverse-mapping behavior, pair this file with the corresponding field-definition header and the call sites that issue register writes; this file alone only answers “where,” not “how” or “when.”

### Chunk 7: `chunk-feb2f6512d86-00007-of-00007`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

This chunk is the tail of a generated offset header for DCN 3.0.2 AMD display/audio hardware. It contains only `#define` constants, mapping Azalia/HD-audio endpoint register names to per-endpoint indirect offsets. No logic is present; its purpose is ABI-stable naming for low-level register programming.

Important symbol groups visible here:
- `ixAZF0ENDPOINT{1..7}_...`: output audio endpoint register offsets.
- `ixAZF0INPUTENDPOINT{0..7}_...`: input audio endpoint register offsets.
- Repeated output families include converter setup (`...CONVERTER_FORMAT`, `...CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`), capability discovery (`...AUDIO_WIDGET_CAPABILITIES`, `...STREAM_FORMATS`, `...SUPPORTED_SIZE_RATES`), sink/EDID-like data (`...AUDIO_DESCRIPTOR0..13`, `...SINK_INFO0..8`), transport/status (`...LPIB*`, `...DIGITAL_OUTPUT_STATUS`, `...FORMAT_CHANGED`), hotplug/interrupt plumbing (`...HOT_PLUG_CONTROL`, `...UNSOLICITED_RESPONSE*`, `...AUDIO_*_INT_STATUS`), and HDMI/DP channel-status overrides (`...CODEC_CS_OVERRIDE_0..8`).
- Input endpoints expose a smaller schema: converter controls, pin capabilities, pin sense/widget control, multichannel/HBR, channel allocation, hotplug/config-default, LPIB snapshotting, input status, and infoframe state.

Dependencies and integration role:
- These macros are meant to be included by AMD DRM display/audio driver code that performs indexed MMIO or register-window access.
- They likely pair with separate mask/shift headers and register access helpers elsewhere in the tree; this file only supplies numeric offsets.
- Every `addressBlock` declares `base address: 0x0`, so differentiation is entirely in the symbolic prefix and the surrounding access path chosen by the caller.

Risks and maintenance notes:
- The file is highly repetitive and appears machine-generated; manual edits are error-prone, especially cross-endpoint copy/paste drift.
- Because offsets repeat across endpoint namespaces, using the wrong endpoint prefix would silently target the wrong hardware block.
- This chunk starts mid-definition for `AZF0ENDPOINT1`, so any review of endpoint1 completeness must consult the earlier chunk.
- The output and input endpoint register sets are similar but not identical; code must not assume feature parity across both families.

Study notes:
- Treat this as a register catalog, not behavior documentation.
- The naming hierarchy is meaningful: `ENDPOINT` vs `INPUTENDPOINT`, `CONVERTER` vs `PIN`, then `PARAMETER`/`CONTROL`/`STATUS`.
- Repeated offsets across endpoints suggest common per-link hardware instances, with the software selecting an instance by namespace plus outer register-routing logic.
