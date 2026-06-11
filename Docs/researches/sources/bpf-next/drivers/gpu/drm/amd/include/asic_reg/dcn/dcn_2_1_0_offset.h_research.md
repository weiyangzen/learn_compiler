# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h/chunk-ec1d9a96fbcb-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h/chunk-ec1d9a96fbcb-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h/chunk-ec1d9a96fbcb-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h/chunk-ec1d9a96fbcb-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h/chunk-ec1d9a96fbcb-00005-of-00006_research.md` |
| 6 | 1310720-1394464 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h/chunk-ec1d9a96fbcb-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ec1d9a96fbcb-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`

- **Purpose:** Partial MMIO register-offset map for AMD DCN 2.1 display hardware. It is a pure macro header that names register addresses and `*_BASE_IDX` values for many display blocks; no code, data structures, or logic appear in this chunk.
- **Important symbols/configuration:** The file is organized by `addressBlock` comments plus a base address, then `#define mm...` entries. Each logical register usually has two macros: the register offset (`mm...`) and a bank/index selector (`mm..._BASE_IDX`).
- **Major register families visible here:** VGA/legacy display decode (`mmVGA_*`, `mmCRTC8_*`, `mmSEQ8_*`), DCCG clocking and DTO control (`mmPHYPLL*`, `mmDP_DTO*`, `mmDCCG_*`, `mmDENTIST_DISPCLK_CNTL`), DC performance monitors (`mmDC_PERFMON0..7_*`), DMU/DMCU power and firmware interface (`mmDMU_*`, `mmDMCU_*`), interrupt routing/status (`mmDISP_INTERRUPT_STATUS*`, `mm*_INTERRUPT_DEST`), writeback/scaler/MCIF (`mmWB_*`, `mmWBSCL_*`, `mmMCIF_WB*_*`), HDA/Azalia audio blocks (`mmAZ*`, `mmAZALIA_*`), DCHUBBUB memory/VM/arbitration (`mmDCHUBBUB_*`, `mmDCN_VM_*`), and HUBP/HUBPREQ/HUBPRET/CURSOR blocks for display pipes 0 and 1.
- **Addressing pattern:** Repeated blocks for multiple instances use distinct prefixes and shifted offsets rather than arrays, e.g. `OTG0..3`, `MCIF_WB0/1`, `HUBP0/1`, `HUBPREQ0/1`, `CURSOR0_0/0_1`. This is typical generated register metadata for per-pipe hardware programming.
- **Dependencies:** This header is only useful when paired with driver MMIO access helpers and usually companion mask/shift headers for bitfields. The chunk itself provides offsets only; field meanings, register semantics, and programming sequences are not present here.
- **Integration role:** Driver bring-up, mode-setting, memory programming, interrupt routing, power gating, VM context setup, writeback, cursor control, and audio transport code would reference these macros to emit correct register reads/writes for DCN 2.1 silicon.
- **Notable details:** Some legacy VGA aliases share the same numeric offset (`mmCRTC8_IDX`/`mmCRTC8_DATA`, `mmATTRDW`/`mmATTRX`/`mmATTRDR`/`mmGENMO_WT`/`mmGENS0`/`mmGENENB`), reflecting port-style register semantics rather than distinct MMIO locations. VM support is extensive in this chunk, with contexts `0..15` and fault/default-address registers, indicating display-side address translation is hardware-configurable.
- **Risks:** Easy to misuse because names are mechanically similar and many values differ only by suffix. Wrong `BASE_IDX`, wrong instance prefix, or confusion between aliased offsets can silently target the wrong hardware block. Because this file has no type safety or comments beyond block labels, call sites must already know valid sequencing and bitfield meanings. The chunk is also truncated mid-definition at `mmCURSOR0_1_DMDATA_SW_CNTL`, so this is not the full file.
- **Study notes:** Treat this as generated ABI-like hardware metadata, not handwritten logic. Read it by subsystem and by instance replication pattern. When tracing driver behavior, start from a runtime register write in code, map it to the block prefix here, then consult the matching mask/shift definitions and hardware programming path to recover actual semantics.

### Chunk 2: `chunk-ec1d9a96fbcb-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`

Purpose: this chunk is a generated register-offset map for AMD DCN 2.1.0 display hardware. It contains `#define` macros for MMIO register addresses plus companion `*_BASE_IDX` values, grouped by hardware `addressBlock` comments. The visible slice starts mid-block (`CURSOR0_1`) and covers large portions of HUBP/HUBPREQ/HUBPRET/CURSOR/DC_PERFMON blocks for pipe instances 2 and 3, then DPP-side blocks for instances 0 through 3.

Important symbols/configuration:
- `mmHUBP2_*`, `mmHUBP3_*`: HUBP surface/addressing/viewport/request-control registers such as `DCSURF_*`, `DCHUBP_*`, and clock/debug registers.
- `mmHUBPREQ2_*`, `mmHUBPREQ3_*`: request/prefetch/TTU/QoS/VM/flip timing registers; these are the densest sets in the chunk and include primary/secondary surface and metadata address registers, timing watermarks, cursor settings, and VM aperture/TLB control.
- `mmHUBPRET2_*`, `mmHUBPRET3_*`: read-line and memory-power control/status for HUBP return/read buffering.
- `mmCURSOR0_2_*`, `mmCURSOR0_3_*`: cursor plane control, position, hotspot, stereo, DMDATA, and power-state registers.
- `mmDC_PERFMON8_*` through `mmDC_PERFMON13_*`: display performance-monitor counter/control/value registers, attached to HUBP/DPP blocks.
- `mmDPP_TOP[0-3]_*`, `mmCNVC_CFG[0-3]_*`, `mmCNVC_CUR[0-3]_*`, `mmDSCL[0-3]_*`, `mmCM[0-3]_*`: per-pipe display post-processing registers for top control, format conversion, cursor conversion, scaler, and color-management pipeline.
- Nearly every register has `*_BASE_IDX 2`; in this file that looks like a fixed indexing convention used by the register-access layer rather than per-register logic.

Dependencies and integration role:
- This header is data-only: no functions, structs, or logic. It depends on external driver code to consume these macros in register read/write helpers.
- Naming strongly indicates pairing with other ASIC headers that define bitfields/masks for the same registers; this file only supplies offsets.
- The `addressBlock` and `base address` comments are the key integration hints: driver code can map a logical pipeline block to the correct register bank and instance-specific offsets.

Risks:
- No type safety or validation: using the wrong instance macro (`HUBP2` vs `HUBP3`, `DPP0` vs `DPP1`) would silently target the wrong hardware block.
- The file is highly repetitive and appears generated, so manual edits are risky and likely to diverge from upstream generation sources.
- This chunk is partial: it begins in the middle of one cursor block and ends in the middle of `CM3`, so conclusions should stay limited to naming/layout patterns visible here.

Study notes:
- The naming pattern is consistent: `mm<block><instance>_<register>` for offsets, plus `<same>_BASE_IDX`.
- For display-pipe study, read the blocks in pipeline order: `HUBP/HUBPREQ/HUBPRET/CURSOR` for fetch-side work, then `DPP_TOP/CNVC/DSCL/CM` for post-fetch processing.
- Repetition across instances 0-3 is useful for spotting per-pipe equivalence: the register sets are structurally mirrored with only instance numbers and offsets changed.

### Chunk 3: `chunk-ec1d9a96fbcb-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h` (chunk `00003/00006`)

Purpose: this chunk is a dense register-offset map for DCN 2.1.0 display hardware blocks in AMD DRM. It defines symbolic MMIO addresses and `*_BASE_IDX` values for color-management, composition, output formatting, perf counters, ABM/backlight, DSC routing, and ODM input blocks. There is no executable logic here; the value is in giving stable names to hardware registers.

Important symbols/configuration:
- DPP color pipeline, instance 3: `mmCM3_CM_DGAM_*`, `mmCM3_CM_BLNDGAM_*`, `mmCM3_CM_SHAPER_*`, `mmCM3_CM_3DLUT_*`, plus `mmCM3_CM_MEM_PWR_*`, `mmCM3_CM_HDR_MULT_COEF`, `mmCM3_CM_COEF_FORMAT`. These cover degamma, blend gamma, shaper LUTs, 3D LUT programming, and memory power/debug controls.
- Perfmon blocks: `mmDC_PERFMON14_*`, `mmDC_PERFMON15_*`, `mmDC_PERFMON16_*` expose per-block counters/state for display performance monitoring.
- MPC/MPCC composition: repeated `mmMPCC[0-7]_*` groups define per-compositor selection, gain, background color, update-lock, stall, and status registers. Global MPC control appears in `mmMPC_*`, including CRC, pending/taken status, vupdate lock sets, output muxing, and denorm/clamp controls.
- MPCC output gamma: repeated `mmMPCC_OGAM[0-7]_*` groups mirror LUT/RAM A/RAM B programming for each MPCC output gamma block.
- MPC output CSC: `mmMPC_OUT[0-3]_CSC_*` plus `mmMPC_OUT_CSC_COEF_FORMAT` define output color-space conversion matrices.
- OPP/output pipeline blocks: repeated `mmFMT[0-5]_*`, `mmDPG[0-5]_*`, `mmOPPBUF[0-5]_*`, `mmOPP_PIPE[0-5]_*`, `mmOPP_PIPE_CRC[0-5]_*` cover formatter, test-pattern generator, output buffering, pipe control, and CRC capture.
- ABM/backlight: `mmBL1_PWM_*` and `mmDC_ABM1_*` provide adaptive backlight management, histogram/luma stats, thresholds, and PWM control.
- DSC forwarding: `mmDSCRM[0-5]_DSCRM_DSC_FORWARD_CONFIG`.
- ODM input routing: `mmODM[0-3]_OPTC_*` define input source, format, bpp, width, clock, and memory config.
- `*_BASE_IDX` is consistently `2` in this chunk; callers likely combine these constants with a shared register-base selection scheme.

Dependencies and integration role:
- This header is a low-level dependency of AMD display-driver code that performs register reads/writes; the names here are the bridge between higher-level pipeline programming and raw MMIO offsets.
- The `// addressBlock:` and `// base address:` comments show how registers are grouped by hardware IP block and instance. Repeated families with fixed strides (`MPCC0..7`, `FMT0..5`, `OGAM0..7`, `ODM0..3`) are especially important for code that indexes block instances.
- On its own, this file only gives offsets. Real register programming also needs field definitions/masks from companion headers and MMIO access helpers from surrounding driver code, which are not shown here.

Risks:
- Because this is pure address data, any wrong constant silently misprograms hardware; failures would appear as bad color output, broken routing/composition, CRC/perfmon errors, or display hangs rather than compile errors.
- The repeated instance patterns invite copy/paste/indexing mistakes. Study the stride regularity, but do not assume every block is perfectly uniform without checking the actual defines.
- LUT-related registers (`*_LUT_INDEX`, `*_LUT_DATA`, `*_WRITE_EN_MASK`, RAMA/RAMB region controls) are especially sensitive: mixing block/instance families would corrupt color pipeline state.
- `BASE_IDX` uniformity in this chunk should not be generalized to the whole file or other ASIC generations without verification.

Study notes:
- Read this chunk as a hardware map, not as API design. Group by block family first: DPP CM, MPC/MPCC, OPP, ODM, perfmon.
- The most structurally important repeated programming model here is LUT-based color processing: index/data registers plus RAMA/RAMB piecewise-region control.
- Instance numbering and address-block comments are the quickest way to correlate registers with pipeline stages: DPP color management feeds MPC composition, then MPCC OGAM / MPC CSC, then OPP formatter/output, then ODM routing.
- For later research, pair these offsets with the corresponding shift/mask header and with code that writes one representative family such as `CM_SHAPER`, `MPCC_CONTROL`, or `FMT_BIT_DEPTH_CONTROL`.

### Chunk 4: `chunk-ec1d9a96fbcb-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`

This chunk is an auto-generated MMIO offset table for DCN 2.1.0 display hardware. It contains only `#define` constants, mapping symbolic register names to numeric offsets plus a parallel `*_BASE_IDX` selector, so higher-level display code can address ASIC blocks without hardcoding literals.

Important visible register families:
- `mmODM{3,4,5}_...`: Output Data Merger input/control registers such as data source, format, BPP, width, clock, and memory config.
- `mmOTG{0..5}_...`: large repeated timing-generator banks covering horizontal/vertical timing, blanking, sync, triggers, frame counters, CRC windows/results, stereo/3D, GSL/global sync, DRR, DSC start position, update locks, and interrupt positions.
- `mmDWB_SOURCE_SELECT`, `mmGSL_SOURCE_SELECT`, `mmOPTC_CLOCK_CONTROL`, `mmODM_MEM_PWR_*`: OPTC-wide misc and power/clock control.
- `mmDC_PERFMON17_*`, `mmDC_PERFMON18_*`: display performance monitor counter/control blocks.
- `mmDC_I2C_*`: DDC/I2C controller, transactions, per-DDC speed/setup, EDID detect, and read-request interrupt support.
- `mmDIO_*`, `mmHPD{0..4}_*`: DIO scratch/power/clock state and HPD interrupt/control/filter registers.
- `mmDP_AUX{0..4}_*`: DP AUX software, arbitration, PHY, low-speed data, GTC sync, and wake control.
- `mmDIG{0..2}_*`: digital encoder/HDMI/audio formatter/TMDS control registers.
- `mmDP{0,1}_*`: DisplayPort main-link/video/DPHY/training/secondary-packet/MSE/DSC/ALPM registers.
- The chunk ends partway through `mmDIG2_*`, so that bank is incomplete here.

Dependencies and integration role:
- This header is data-only; it depends on external register access code to interpret these macros as MMIO offsets.
- Naming and repetition show it is meant to pair with per-register field definitions from separate headers and with generation-specific DCN display code.
- `addressBlock` and `base address` comments segment the hardware IP blocks and instance banks; the `*_BASE_IDX` values appear uniform as `2` in this chunk, suggesting a shared register aperture/indexing convention.

Risks:
- These values are ABI-like for the hardware interface; any wrong offset silently targets the wrong register.
- Repeated near-identical banks (`OTG0..5`, `DIG0..2`, `DP0..1`, `AUX0..4`) are easy to misuse via copy/paste or wrong instance selection.
- This chunk alone does not define bitfields, access width, reset values, or sequencing constraints, so it is unsafe to infer programming behavior from offsets alone.
- The file is partial here; missing earlier/later regions may contain related instances or companion blocks needed to understand full coverage.

Study notes:
- Read this as a register namespace map, not executable logic.
- The strongest pattern is instancing: once one `OTG`/`DIG`/`DP` bank is understood, later banks are mostly the same register layout at different offsets.
- For reverse-mapping driver behavior, start from high-signal registers in each family: `OTG_*_CONTROL`, `OTG_*_UPDATE_LOCK`, `DP*_DP_LINK_CNTL`, `DP*_DP_DPHY_*`, `DIG*_HDMI_CONTROL`, `DC_I2C_TRANSACTION*`, `DP_AUX*_AUX_CONTROL`.
- Keep block boundaries from the `addressBlock` comments; they are the main structural clue available in this chunk.

### Chunk 5: `chunk-ec1d9a96fbcb-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`

Partial view of a generated AMD DCN 2.1.0 register-offset header. This chunk is purely preprocessor data: symbolic register names mapped to MMIO or indexed-register offsets, plus companion `*_BASE_IDX` constants. Its purpose is to let DRM/AMDGPU display code address hardware blocks by stable symbolic names instead of raw literals.

Important visible symbol groups:
- `mmDIG2_*`, `mmDIG3_*`, `mmDIG4_*`: DIG/HDMI/AFMT/TMDS register banks for display output engines. Visible subgroups cover HDMI packet control, ACR, audio info, TMDS control, CRC/test pattern, lane enable, and force-disable.
- `mmDP2_*`, `mmDP3_*`, `mmDP4_*`: DisplayPort transmitter blocks. Symbols cover link control, pixel format/MSA fields, DPHY training/scrambling/CRC, secondary-data packet framing, MSE/MSO/DSC, and ALPM.
- `mmDC_*`, `mmUNIPHY*_*`, `mmLVTMA_*`, `mmBL_PWM_*`, `mmDC_GPIO_*`, `mmPHY_AUX_CNTL`: DCIO/chip-level plumbing for PHY routing, panel power sequencing, backlight PWM, GPIO/DDC/HPD/AUX pads.
- `mmDSC_TOP[0-5]_*`, `mmDSCCIF[0-5]_*`, `mmDSCC[0-5]_*`, `mmDC_PERFMON19-24_*`: six DSC engines with repeated control/status/PPS/error/buffer/perfmon register layouts.
- `mmDMCUB_*`: DMCUB microcontroller windows, interrupt/mailbox/scratch/timer/security/memory registers.
- `mmMCIF_WB2_*`: writeback memory client buffer management and buffer-address programming.
- `mmDCHVM_*`: HVM/IOMMU-related control/status.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: legacy VGA indexed register IDs.
- `ixAZALIA_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZF0STREAM*_*`: HDA/Azalia codec, pin, sink-info, CRC, and per-stream indexed registers.

Dependencies and integration role:
- This file is data-only and is meant to be consumed by other AMD display driver code that performs register reads/writes.
- The naming scheme ties each macro to a specific hardware IP block and instance; repeated blocks (`DIGn`, `DPn`, `DSCn`) suggest higher-level code can reuse the same programming flow with different macro families.
- `*_BASE_IDX` is part of the addressing contract; most blocks here use `2`, while `DCHVM`/VGA examples use `3`, so callers likely combine offset plus base-index selection.
- DSC and DMCUB entries are especially ABI-sensitive because firmware/driver coordination depends on exact mailbox, scratch, region, and PPS register layouts.

Risks:
- This is almost certainly auto-generated; manual edits would be brittle and can silently desynchronize driver code from ASIC documentation.
- The chunk begins mid-token (`ACKET_CONTROL1`), so it is not a complete file view; conclusions should stay limited to visible macro families.
- Instance-heavy repetition makes copy/paste mistakes easy if any surrounding code selects the wrong `DIG/DP/DSC` bank.
- No type safety: all semantics are encoded in names, so misuse is only caught at runtime on hardware.

Study notes:
- Read by address block, not linearly. Each `// addressBlock:` comment marks a hardware submodule boundary and is the best unit for understanding usage.
- The `DP*_DP_DSC_*` and standalone `DSCC*_*` groups are distinct: one is DP-link-side DSC integration, the other is the DSC compressor block itself.
- The DMCUB mailbox/window/scratch ranges are the most likely integration points for firmware interaction.
- For later cross-reference, pair this header with matching bitfield/mask headers and the display register access code; offsets alone do not describe field layout or programming sequence.

### Chunk 6: `chunk-ec1d9a96fbcb-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`

This chunk is the tail of a generated register-offset header for DCN 2.1 AMD display/audio hardware. It defines `#define` constants only: no code paths, types, or logic. The visible portion maps Azalia/HDA-style indirect register indices for `AZF0` output endpoints `0..7` and input endpoints `0..7`, with comments marking each `addressBlock` and `base address: 0x0`.

Important symbol families:
- Output endpoint blocks: `ixAZF0ENDPOINT{N}_...` for `N=0..7`.
- Input endpoint blocks: `ixAZF0INPUTENDPOINT{N}_...` for `N=0..7`.
- Common output converter/pin controls include:
  - converter setup: `...CONVERTER_FORMAT`, `...CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`
  - capability queries: `...AUDIO_WIDGET_CAPABILITIES`, `...STREAM_FORMATS`, `...SUPPORTED_SIZE_RATES`
  - timing/counter controls: `...GTC_EMBEDDING`, `...GTC_COUNTER_DELTA{,_MIN,_MAX}`
  - sink/EDID-like audio metadata: `...AUDIO_DESCRIPTOR0..13`, `...SINK_INFO0..8`
  - hotplug / unsolicited response / configuration / status: `...HOT_PLUG_CONTROL`, `...UNSOLICITED_RESPONSE{,_FORCE}`, `...DIGITAL_OUTPUT_STATUS`
  - transport/buffer timing: `...LPIB`, `...LPIB_SNAPSHOT_CONTROL`, `...LPIB_TIMER_SNAPSHOT`
  - audio event/status registers: `...AUDIO_ENABLE_STATUS`, `...AUDIO_ENABLED_INT_STATUS`, `...AUDIO_DISABLED_INT_STATUS`, `...AUDIO_FORMAT_CHANGED_INT_STATUS`
- Input endpoint blocks mirror the converter/pin model but are smaller; notable input-only names here are `...CHANNEL_ALLOCATION`, `...INPUT_STATUS_CONTROL`, and `...INFOFRAME`.

Dependencies and integration role:
- This header is ABI-like data for low-level driver code that needs exact register indices. The naming strongly suggests it is paired with code that selects an endpoint block and performs indirect register access; the repeated per-endpoint offsets show the same register layout replicated across endpoints.
- The chunk depends only on the C preprocessor and surrounding include guards; semantically it depends on consumers honoring these exact numeric offsets.

Risks:
- High duplication means any generation or transcription error can silently affect only one endpoint block while looking visually correct.
- Because values repeat across endpoint numbers, consumers must combine the right endpoint selector with the right `ix...` macro; using endpoint-`N` constants with the wrong selected block would program the wrong codec node.
- This chunk starts mid-token (`ETER_AUDIO_WIDGET_CAPABILITIES`), so it is not a standalone-valid view; that looks like chunk truncation rather than a reliable source defect.
- These constants are hardware-contract sensitive. Renames are low risk, numeric changes are high risk.

Study notes:
- Read the file as a table, not as handwritten code.
- Output endpoints expose richer sink/output state: descriptors, sink info, channel speaker mapping, codec CS override, wireless-display/keepalive, and enable/format interrupts.
- Input endpoints expose a narrower capture/ingest surface: format, stream ID, multichannel enable, channel allocation, LPIB timing, and infoframe/status.
- The repeated `0x0001..0x006e` pattern across endpoints is the main structural fact in this chunk.
