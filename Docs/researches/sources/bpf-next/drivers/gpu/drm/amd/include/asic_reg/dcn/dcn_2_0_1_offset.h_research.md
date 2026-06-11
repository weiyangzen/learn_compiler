# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h/chunk-3e90b2f51b99-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h/chunk-3e90b2f51b99-00002-of-00003_research.md` |
| 3 | 524288-632888 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h/chunk-3e90b2f51b99-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3e90b2f51b99-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`

Purpose: this header is a register-offset table for AMD DCN 2.0.1 display hardware. It defines `mm*` macros mapping logical register names to fixed MMIO offsets, plus companion `*_BASE_IDX` constants. The file is declarative only: no functions, types, or logic, just the address contract that low-level display code uses to program hardware blocks.

Important symbols/configuration: the chunk covers several major register families, grouped by `// addressBlock:` comments. Clocking/timing and top-level display control appear first (`mmPHYPLLA_PIXCLK_RESYNC_CNTL`, `mmDP_DTO*`, `mmDCCG_*`, `mmDENTIST_DISPCLK_CNTL`, `mmRBBMIF_*`). Audio/HDA registers follow (`mmAZALIA_*`, `mmAZF0*`, `mmREG_DC_AUDIO_*`). Memory/display hub plumbing is heavily represented via `mmDCHUBBUB_*` and per-pipe blocks for `HUBP`, `HUBPREQ`, `HUBPRET`, and `CURSOR` instances 0-3. Later sections expose display pipe processor blocks: `DPP_TOP*`, `CNVC_CFG*`, `CNVC_CUR*`, `DSCL*`, and large color-management sets `CM0_*` and `CM1_*` with gamma, blend-gamma, shaper, and 3D LUT registers. The repeated instance naming pattern is important: offsets are replicated per hardware pipe with different numeric suffixes and different base addresses in comments.

Dependencies: this file depends on consumers knowing the semantic meaning of each register name; that meaning is not present here. In practice, code using these macros will need register field/mask definitions and MMIO read/write helpers, but those are not visible in this chunk. The `*_BASE_IDX` values look like metadata for register addressing tables or macro expansion elsewhere; visible values vary between `1` and `2`, so consumers must not assume one global base index.

Integration role: this header is part of the ABI between driver code and the ASIC. It lets DCN-specific driver paths assemble exact addresses for clock generators, hubbub arbitration/watermarks, surface addresses/flip state, cursor planes, scaling, and color pipelines. The repeated per-pipe layout suggests higher-level code can program multiple planes/pipelines by selecting the appropriate macro family rather than computing offsets ad hoc.

Risks: correctness is entirely in the numeric constants, so any mismatch causes silent hardware misprogramming. The file is large and repetitive, which makes copy/paste or regeneration mistakes hard to spot in review. Similar names with tiny suffix differences (`*_C`, `*_HIGH`, `*_STATUS`, instance numbers) raise the risk of using the wrong register. `BASE_IDX` differences add another subtle failure mode. This chunk is also partial and truncated mid-block (`mmDSCL2_LB_DATA_FORMAT_BASE_IDX`), so visible notes cannot confirm the full file structure or whether later instances continue the same pattern.

Study notes: treat the file as generated register inventory, not hand-written logic. Read it by subsystem, using `addressBlock` boundaries first, then instance patterns second. The most useful mental grouping in this chunk is: clock/control (`DCCG`), hubbub arbitration (`DCHUBBUB`), per-plane memory fetch (`HUBP/HUBPREQ/HUBPRET`), cursor, then pixel processing (`DPP/CNVC/DSCL/CM`). When tracing driver code, these macro families should tell you which hardware stage a write targets even before looking up bitfields.

### Chunk 2: `chunk-3e90b2f51b99-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`

This chunk is a pure register-offset table for AMD DCN 2.0.1 display hardware. It defines `#define` macros mapping hardware register names to MMIO offsets, plus companion `*_BASE_IDX` macros, and groups them by `addressBlock` comments such as DPP, CM, MPC/MPCC, OPP, OTG, ODM, and DC I2C. There is no executable logic here; its purpose is to give low-level display driver code stable symbolic names for programming display pipeline registers.

Important symbols in this slice are the repeated per-instance register families:
- `mmCM2_*` and `mmCM3_*`: color-management blocks for DPP instances 2 and 3, including ICSC, gamut remap, DGAM/BLNDGAM LUT programming, shaper LUTs, HDR coefficients, 3D LUT control, and memory power/status registers.
- `mmDSCL3_*`, `mmCNVC_CFG3_*`, `mmCNVC_CUR3_*`, `mmDPP_TOP3_*`: DPP3 front-end blocks for scaling, format conversion, cursor, and top-level DPP control.
- `mmMPCC0_*` through `mmMPCC4_*`, `mmMPC_*`, `mmMPCC_OGAM[0-4]_*`, `mmMPC_OUT*_*`: multi-plane composition and output-gamma programming, with per-MPCC blending state, muxing, background colors, stalls, output CSC, and OGAM LUT regions.
- `mmFMT0_*`, `mmFMT1_*`, `mmDPG0_*`, `mmDPG1_*`, `mmOPPBUF*_*`, `mmOPP_PIPE*_*`, `mmOPP_PIPE_CRC*_*`: output pixel processor formatting, test pattern generation, output buffering, and CRC capture.
- `mmODM[0-1]_*`, `mmOTG[0-1]_*`: output data merger and timing-generator programming, including totals, blank/sync windows, interrupts, CRC windows, stereo/3D, global sync, DRR, DSC start position, and update locks.
- `mmDC_I2C_*`: display I2C/DDC engine control and transaction registers.

Configuration patterns visible in the chunk:
- Naming encodes hardware block and instance number directly, for example `CM2` versus `CM3`, `MPCC0` through `MPCC4`, `OTG0` and `OTG1`.
- `addressBlock` and `base address` comments act as the structural map for generated definitions.
- `*_BASE_IDX` is uniformly `2` in this slice, which suggests the caller must combine logical offset plus a common register aperture/indexing scheme elsewhere.
- Large LUT-oriented blocks expose indexed write/data/control triplets plus many `RAMA/RAMB_*` region and slope/start/end controls, indicating piecewise-linear gamma/shaper/OGAM hardware tables rather than simple flat arrays.

Dependencies and integration role:
- This header depends only on the C preprocessor; there are no structs, enums, or helper macros visible in the chunk.
- Its real integration point is external: driver code can include this header and pair these offsets with MMIO read/write helpers and bitfield-mask headers to program the DCN display pipeline.
- The repeated block structure makes it suitable for code that abstracts over pipe/plane instances by selecting the appropriate register-name family.

Risks and maintenance concerns:
- This is data-heavy and likely generated; any mismatch with silicon documentation would silently misprogram hardware.
- Instance-number confusion is easy: `CM2`/`CM3`, `DSCL3`, `MPCCn`, `OTGn`, `FMTn`, and `OGAMn` are nearly identical structurally but distinct in offset space.
- LUT region definitions are long and repetitive, so manual edits would be error-prone; missing or shifted defines could break whole programming sequences.
- Because this is only a chunk, coverage is partial: the file clearly contains other block instances and earlier/later registers not visible here.

Study notes:
- Read this as a hardware address catalog, not as behavior.
- Start from block comments (`dpp`, `cm`, `mpc`, `opp`, `optc`, `i2c`) to map the display pipeline stages.
- When tracing a feature, look for its control/index/data trio first, then related `MEM_PWR_*`, CRC, or update-lock registers nearby.
- The strongest signal in this chunk is pipeline replication: the same functional units are instantiated per display pipe with different offset ranges.

### Chunk 3: `chunk-3e90b2f51b99-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`

This chunk is a generated register-offset header for AMD DCN 2.0.1 display hardware. It defines symbolic MMIO/indexed register addresses as preprocessor macros, grouped by hardware block via `// addressBlock:` comments. The file is data-only: no functions, structs, or logic, but it is still ABI-critical because display, AUX/I2C, HPD, HDMI/DP, GPIO, and Azalia audio code will compile these constants directly into register access paths.

Important visible symbol families:
- `mmDC_I2C_*`: DDC/I2C transaction and EDID-detect register offsets.
- `mmDIO_*`, `mmDIG_SOFT_RESET`: display I/O scratch, memory-power, clock, interrupt, and reset control.
- `mmHPD0_*`, `mmHPD1_*`: hot-plug-detect status/control blocks.
- `mmDP_AUX0_*`, `mmDP_AUX1_*`: DisplayPort AUX engine control/status/data and DPHY tuning/status.
- `mmDIG0_*`, `mmDIG1_*`: digital encoder/HDMI/audio formatter/TMDS controls, with large repeated per-instance register sets.
- `mmDP0_*`, `mmDP1_*`: DisplayPort link, MSA, DPHY, secondary packet, MSE, DSC, and metadata transmission registers.
- `mmDCIO_*`, `mmUNIPHY*`, `mmDC_GPIO_*`, `mmPHY_AUX_CNTL`, `mmAUXI2C_PAD_ALL_PWR_OK`: chip-level display I/O, GPIO, PHY, and pad control.
- `ixAZF0ENDPOINT*` and `ixAZF0INPUTENDPOINT*`: indexed Azalia/HDMI audio codec endpoint and input-endpoint registers, distinct from `mm*` MMIO naming.

Configuration/pattern notes visible in the chunk:
- Nearly every MMIO macro has a paired `*_BASE_IDX` macro, and in this chunk they are consistently `2`.
- Address block comments expose per-instance spacing, e.g. `hpd1` base `0x20`, `dp_aux1` base `0x70`, `dig1`/`dp1` base `0x400`, showing how replicated hardware instances are laid out.
- Naming is highly regular: same functional register families are cloned across lane/engine instances (`DIG0` vs `DIG1`, `DP0` vs `DP1`, `AUX0` vs `AUX1`).

Dependencies and integration role:
- Intended for inclusion by low-level AMDGPU/DC display code that performs register reads/writes against DCN 2.0.1 hardware.
- It likely works alongside separate mask/shift headers and register access helpers; this file supplies only offsets/indices, not bitfield definitions.
- The `ix*` endpoint definitions are for indexed codec programming paths, so audio/display integration code depends on both `mm*` and `ix*` namespaces.

Risks:
- No type safety or namespace isolation beyond naming conventions; using `DIG1` offsets in `DIG0` code is an easy copy/paste failure mode.
- The file is repetitive and machine-generated in style, so manual edits are risky and hard to review.
- Comments are the only structural grouping; consumers must already know which access path uses `mm*` direct offsets versus `ix*` indexed registers.
- Because this is only a partial chunk, block coverage is incomplete; earlier/later definitions may provide related instances or shared register families not visible here.

Study notes:
- Read this as a hardware map, not logic. Start from block comments, then track repeated register families across instances to understand engine replication.
- `DIG*` covers HDMI/TMDS/audio formatter controls; `DP*` covers DisplayPort transport/link training; `DP_AUX*` covers AUX channel transactions; `HPD*` covers cable events.
- The Azalia endpoint tables suggest HDMI/DP audio codec exposure is tightly integrated into the display engine register model.
