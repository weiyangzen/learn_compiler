# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h/chunk-3bfaab2f04c9-00001-of-00002_research.md` |
| 2 | 262144-494513 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h/chunk-3bfaab2f04c9-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3bfaab2f04c9-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h` (chunk 1)

This chunk is a generated-style register map header for AMD DCE 8.0 display hardware. It contains only preprocessor constants mapping symbolic register names to MMIO or indexed-register offsets; there is no executable logic, no structs, and no comments beyond the file banner. Its purpose is to give low-level DRM/AMD display code stable names for hardware registers instead of hard-coded addresses.

Important symbol patterns visible here:
- `mm...` names are direct register offsets, e.g. `mmCRTC0_CRTC_H_TOTAL`, `mmDCP0_GRPH_CONTROL`, `mmDIG0_HDMI_CONTROL`.
- `ix...` names are indexed/debug register IDs, e.g. `ixDMIF_DEBUG02_CORE0`, `ixDCIO_DEBUG1`.
- Many registers have both a generic alias and per-instance aliases pointing at different offsets, e.g. `mmCRTC_H_TOTAL` plus `mmCRTC0_CRTC_H_TOTAL` through `mmCRTC5_CRTC_H_TOTAL`.
- The file is heavily instance-replicated across hardware blocks: `PIPE0..5`, `CRTC0..5`, `DCP0..5`, `DIG0..6`, `DC_PERFMON0..9`, `UNIPHY0..6`.

Major hardware areas covered in this visible chunk:
- Display pipe power-gating and ABM/backlight control: `mmPIPE*_PG_*`, `mmDC_ABM1_*`, `mmBL*_PWM_*`.
- CRTC/DCFE timing and interrupt control: horizontal/vertical totals, syncs, blanking, trigger, snapshot, CRC, test/debug, master update.
- Legacy analog/DAC and performance monitor blocks: `mmDAC_*`, `mmPERFMON_*`.
- Clock-generation and PLL control: `mmDCCG_*`, `mmPLL_*`, `mmPIXCLK*`, `mmDP_DTO*`.
- Memory/display interfaces: `mmDMIF_*`, `mmMCIF_*`, `mmDCI_*`.
- DCIO/GPIO/UNIPHY/PHY plumbing: GPIO pads, DDC/HPD, LVTM power sequencing, UNIPHY transmitter and PLL controls.
- DCP plane pipeline: graphics/overlay surfaces, pitches, flips, cursor planes, CSC, gamma/degamma/regamma, LUTs, CRC/debug.
- Digital output blocks: `mmDIG*_DIG_FE_CNTL`, HDMI packet/control registers, AFMT audio packet registers.

Dependencies and integration role:
- This header is dependency data for driver code that performs register programming. The actual semantics live elsewhere: code using these defines must know which register to read/write, when to lock/update, and how to sequence programming safely.
- The generic/per-instance naming scheme supports common code paths that can target multiple CRTCs/DCPs/DIGs by selecting the right alias for a hardware instance.
- The register groups line up with core display-driver responsibilities: mode setting, plane programming, flips, color management, backlight/ABM, PHY bring-up, and debug/perf instrumentation.

Risks and maintenance concerns:
- This file is extremely brittle to manual edits. A single wrong hex offset or copy/paste mistake would silently program the wrong hardware register.
- The repeated alias pattern makes review difficult; collisions or mismatched instance numbering are easy to miss.
- Consumers must distinguish plain MMIO offsets (`mm`) from indexed register IDs (`ix`); mixing them would break access paths.
- Some generic names alias only one instance’s offset; code must not assume generic symbols are instance-agnostic unless the calling convention explicitly handles rebasing.
- Because this chunk is only part of the file, any study of complete block coverage or missing instances must wait for the remaining chunk.

Study notes:
- Read this file by subsystem, not linearly: CRTC timing, DCP plane/color, clocking/PLL, I/O/UNIPHY, DIG/HDMI.
- Pay attention to naming suffixes: `_CONTROL`, `_STATUS`, `_UPDATE`, `_INUSE`, `_INTERRUPT_CONTROL`, `_TEST_DEBUG_*` usually indicate sequencing points or observability hooks.
- The `*_PRIMARY_SURFACE_ADDRESS`, `*_SECONDARY_SURFACE_ADDRESS`, `*_INUSE`, and `*_UPDATE` groups are likely central for page-flip and double-buffer behavior.
- The dense CSC/gamma/LUT/regamma regions show that DCE 8.0 exposes a substantial fixed-function color pipeline per `DCP` block.

### Chunk 2: `chunk-3bfaab2f04c9-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_d.h`

This chunk is a register-definition header for the DCE 8.0 AMD display engine. It contains only preprocessor constants: `mm*` names for MMIO register offsets and `ix*` names for indexed/debug subregister selectors. The visible portion is dominated by replicated per-instance register maps for display/output pipelines.

Important symbols and layout:
- Digital audio/infoframe/output blocks: `mmAFMT_*`, `mmHDMI_*`, `mmDIG*_AFMT_*`, `mmDIG*_TMDS_*`, `mmDIG*_LVDS_*`, `mmDIG*_DIG_BE_*`. These cover HDMI/AFMT audio packets, AVI/MPEG/generic infoframes, TMDS control, lane enable, and backend enable/control.
- Hotplug and DDC/I2C: `mmDC_HPD*_*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`, `mmDISP_INTERRUPT_STATUS*`. These define the register surface for connector detection, EDID/DDC transport, and display interrupt status.
- DisplayPort transport/AUX: `mmDP*_DP_*`, `mmDP_AUX*_AUX_*`, `ixDP_AUX*_DEBUG_*`. These include link config, MSA, training, CRC, secondary packet/audio timing, fast training, MSE, AUX PHY/state, and AUX debug selectors.
- Microcontroller/compression/output helpers: `mmDMCU_*`, `mmFBC_*`, `mmDVO_*`, `mmDOUT_*`.
- Pipe processing blocks: `mmFMT*`, `mmLB*`, `mmSCL*`, `mmBLND*`, `mmDPG_*`, `mmMVP_*`, `mmSI_*`, `mmSISCL_*`. These map formatter, line buffer, scaler, blender, pipe arbitration, MVP, and surface/image-scaler controls.
- Legacy/VGA/Azalia/audio: `mmGEN*`, `mmDAC_*`, `mmVGA_*`, `mmAZALIA_*`, `ixAZALIA_*`. These expose VGA indexed registers plus HD-audio/Azalia controller, codec, stream, endpoint, and sink/descriptor control registers.
- DMA/tooling: `mmXDMA_*` provides XDMA control/debug offsets.

Dependencies and integration role:
- This header is a data source for driver code that does register reads/writes; it does not implement behavior itself.
- The naming shows strong dependency on companion code that selects the right engine/pipe/link instance and on separate bitfield/mask definitions for individual register fields.
- Aliased names encode both generic and per-instance access paths. Example pattern: `mmDP_LINK_CNTL` and `mmDP0_DP_LINK_CNTL` share the same base offset, while `mmDP1_DP_LINK_CNTL` and later instances advance to other address regions.

Risks and gotchas:
- Many names are synonyms for the same numeric offset. Using the generic alias where a per-instance alias is expected can hide which hardware block is being programmed.
- Instance spacing is block-specific, not globally uniform. Code must not derive addresses by naive arithmetic unless the block explicitly follows a stable stride.
- `mm*` and `ix*` are different access models: direct MMIO versus indexed/debug selector values. Mixing them would program the wrong interface.
- This is a raw address map with no field semantics, locking rules, or sequencing constraints. Safe use depends on external documentation or companion mask headers.
- Some legacy/VGA/Azalia definitions reuse small numeric offsets because they belong to different register windows/interfaces, so address equality alone does not imply the same hardware register.

Study notes:
- Read this file by subsystem, not linearly: AFMT/HDMI/TMDS, HPD/DDC, DP/AUX, pipe blocks, then Azalia/VGA.
- Use naming prefixes to infer hardware scope: `DIGx`, `DPx`, `LBx`, `SCLx`, `BLNDx`, `DMIF_PGx`, `AZF0STREAMx`, `AZF0ENDPOINTx`.
- When tracing driver code, first identify the accessor type and hardware instance, then map it back to the corresponding macro family here.
