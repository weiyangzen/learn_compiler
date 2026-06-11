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
