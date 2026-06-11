# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h/chunk-c09d0573ab9d-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h/chunk-c09d0573ab9d-00002-of-00003_research.md` |
| 3 | 524288-663601 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h/chunk-c09d0573ab9d-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c09d0573ab9d-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`

- **Purpose:** This header is a register map for AMD DCE 11.0 display hardware. It exposes MMIO/indexed-register addresses as preprocessor constants, forming a hardware ABI layer used by DRM/AMDGPU display code to program blocks by register name instead of raw numbers.

- **Important symbols/configuration visible in this chunk:**
  - `mmPIPE*`, `mmDCFEV0_*`, `mmDCPG_*`: display-pipe and power-gating control/status.
  - `mmBL1_PWM_*`, `mmDC_ABM1_*`: backlight PWM and adaptive backlight management registers.
  - `mmCRTC*_*`: large bank of per-CRTC timing, sync, blanking, interrupt, stereo, snapshot, CRC, and status registers for `CRTC0` through `CRTC5`.
  - `mmDAC_*`: DAC control, autodetect, CRC, power, and debug registers.
  - `mmDC_PERFMON*_*`, `mmPERFMON_*`: display performance-monitor counter/control registers with multiple monitor instances.
  - `mmDCCG_*`, `mmPIXCLK*_*`, `mmDP_DTO*_*`, `mmSYMCLK*_*`, `mmPLL_*`, `mmCPLL_*`: clock-generation, DTO, PLL/CPLL, and clock-gating control.
  - `mmDMIF_*`, `mmDVMM_*`, `mmMCIF_*`, `mmDCI_*`: display memory interface, VM/PTE, memory client, arbitration, and debug/status registers.
  - `mmDCIO_*`, `mmUNIPHY*_*`, `mmDC_GPIO_*`, `mmLVTMA_*`: display I/O, PHY/link routing, GPIO/DDC/HPD, panel power-sequencing, and impedance calibration.
  - `mmDCP*_*`, `mmGRPH_*`, `mmCUR_*`, `mmDC_LUT_*`, `mmINPUT_CSC_*`, `mmOUTPUT_CSC_*`, `mmGAMUT_REMAP_*`: display controller plane, framebuffer, cursor, LUT/gamma, CSC, gamut remap, CRC, and pixel-processing registers.

- **Structure/patterns:**
  - Many registers have both a generic alias and per-instance aliases, e.g. `mmCRTC_H_TOTAL` and `mmCRTC0_CRTC_H_TOTAL` share the same address for instance 0.
  - Instance families follow predictable address strides across pipes/CRTCs/DCPs, which is useful when reading driver code that selects blocks dynamically.
  - `ix*` names appear for indexed/debug register spaces rather than flat MMIO offsets.
  - Large `*_RESERVED*` ranges are present for PHY/PLL/CPLL macros; these are address definitions only, without semantic meaning in this file.

- **Dependencies and integration role:**
  - This file depends only on the C preprocessor and its include guard.
  - Its real dependency is external: low-level AMD display code must pair these address constants with register read/write helpers and, typically, companion bitfield/mask headers to manipulate fields safely.
  - It sits at the bottom of the integration stack: mode-setting, page-flip, color-management, clock, power, and link code all rely on these constants being exact.

- **Risks:**
  - Any wrong address is a silent hardware-programming bug: symptoms can be hangs, blank display, timing breakage, or incorrect color/clock behavior.
  - Generic and per-instance aliases can be misused if caller logic mixes “base block” and explicit instance naming inconsistently.
  - `*_RESERVED*` definitions are hazardous for study because they expose addresses but no intent.
  - This is only a partial chunk; the file continues beyond `mmDCP1_DVMM_PTE_CONTROL`, so conclusions should be limited to the visible register families.

- **Study notes:**
  - Treat this as generated data, not hand-authored logic.
  - Read it by subsystem: CRTC timing, DCCG clocks, DMIF/DVMM memory path, DCIO/UNIPHY links, DCP plane/color path.
  - For code research, map any register use back to these prefixes first; the prefix usually reveals the hardware block and pipeline stage immediately.

### Chunk 2: `chunk-c09d0573ab9d-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`

This chunk is a large MMIO register address map for AMD DCE 11.0 display hardware. It contains only `#define` constants, not logic: the value of the file is in providing stable symbolic names for hardware register offsets that other driver code can program.

Purpose and structure:
- The header maps display-engine blocks to register offsets, usually with both a generic block name and per-instance aliases.
- Common pattern: one base symbol plus replicated instance symbols, for example `mmREGAMMA_CONTROL` plus `mmDCP0_REGAMMA_CONTROL` through `mmDCP5_REGAMMA_CONTROL`, or `mmDIG_FE_CNTL` plus `mmDIG0_...` through `mmDIG8_...`.
- The file is effectively ABI-like for the driver/hardware boundary: changing a value changes what hardware register gets touched.

Important visible register families:
- `DCP*` / `GRPH*` / `REGAMMA*`: display pipe and graphics plane control, DVMM page-table control, CRC/debug, flip controls, hardware rotation, regamma LUT programming, alpha, underflow detection, recovery surface addresses.
- `DIG*` / `HDMI*` / `AFMT*` / `TMDS*`: digital front/back end output blocks, HDMI packet/infoframe/audio programming, TMDS serializer control, CRC/debug/test patterns.
- `DMCU*`: display microcontroller control/status, firmware RAM access, interrupt routing, host/uC communication mailboxes.
- `DP*`: DisplayPort link/video/DPHY/MST-secondary-packet control, training patterns, CRC/debug, timing override, MSE rate control.
- `AUX*` / `DP_AUX*`: AUX channel transaction, arbitration, PHY TX/RX control, GTC sync, debug indices.
- `FBC*`: frame-buffer compression control/debug/status.
- `FMT*`: formatter clamp, bit-depth, dithering, CRC/debug.
- `LB*` / `LBV*`: line buffer formatting, memory sizing, vline/vblank counters, keyer colors, urgency/buffer status, debug.
- `MVP*`: multi-view/flip related control and debug.
- `SCL*` / `SCLV*`: scaler coefficient RAM, mode/tap/filter control, scale ratios, viewport/overscan, debug.
- `COL_MAN*`, `INPUT_CSC*`, `OUTPUT_CSC*`, `GAMMA_CORR*`: color management, CSC matrices, pre/post-scale gamma and clamp controls.
- `UNP_*`: unpacker/graphics surface address and DVMM controls.
- Legacy VGA-style indices at the end: `GEN*`, `DAC_*`, `SEQ*`, `CRT*`.

Dependencies and integration role:
- This header depends only on the preprocessor, but operationally it is consumed by low-level DRM/AMDGPU display code that performs register reads/writes.
- The per-instance naming convention is the integration mechanism: higher-level code can select the correct pipe/output instance by choosing the right macro family member.
- The paired naming suggests companion bitfield/shift definitions exist elsewhere, but they are not visible in this chunk.

Risks and sharp edges:
- There is heavy aliasing and repetition; confusing a generic symbol with an instance-specific symbol can target the wrong pipe.
- Addresses are ASIC-generation-specific. Reusing these constants on a different DCE generation would silently program the wrong registers.
- This file gives offsets only, not bit semantics, reset values, or ordering requirements. Safe use requires external knowledge from matching field-definition headers or hardware docs.
- One visible inconsistency appears in the DP scrambler section: `mmDP_DPHY_SCRAM_CNTL` lists `DP0`..`DP6`, then `mmDP8_DP_DPHY_SCRAM_CNTL 0x56b6`; the normal `DP7`/`DP8` progression seen elsewhere is missing/swapped here. That is worth validating before relying on these specific symbols.

Study notes:
- Read the file as a hardware block inventory, not as executable code.
- The fastest way to understand driver call sites is to group by subsystem prefix: `DCP`, `DIG`, `DP`, `AUX`, `SCL`, `FMT`, `LB`, `COL_MAN`.
- When tracing a feature, start from the functional block:
  - plane programming: `GRPH_*`, `UNP_*`, `DCP_*`
  - output format/gamma: `REGAMMA_*`, `FMT_*`, `COL_MAN*`
  - HDMI audio/infoframes: `HDMI_*`, `AFMT_*`
  - DP link training/AUX: `DP_*`, `AUX_*`
- The repeated per-instance offsets also reveal hardware topology: up to 6 DCP/LB/SCL/FMT-style pipes, and up to 9 DIG/DP-style output blocks are visible in this chunk.

### Chunk 3: `chunk-c09d0573ab9d-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`

- Purpose: this chunk is a register-address catalog for DCE 11.0 display hardware. It contains only `#define` constants mapping symbolic register names to MMIO or indexed-register offsets; there is no control flow, data structure, or runtime logic here.

- Important symbol families:
  - Legacy VGA/CRT block: `ixCRT*`, `ixGRA*`, `ixATTR*`, `mmVGA_*`, `mmD1VGA_CONTROL`..`mmD6VGA_CONTROL`.
  - PHY/clocking: `mmPLL_*`, `mmBPHYC_PLL{0,1,2}_*`, `mmVGA*_PPLL_*`, `mmDISPPLL_BG_CNTL`.
  - UNIPHY transmitter/PLL lanes: `mmUNIPHY_*` plus per-instance aliases `mmBPHYC_UNIPHY{0..8}_*`.
  - Display pipe arbitration/power: `mmDPG_*`, `mmDMIF_PG{0..5}_*`, `mmDPGV*_*`.
  - HDMI/DP audio codec and controller space: large `mmAZALIA_*`, `ixAZALIA_*`, stream/endpoint index-data pairs, CRC/debug registers.
  - Blending/front-end/display timing blocks: `mmBLND*_*`, `mmDCFE*_*`, `mmCRTCV_*`, `mmWB_*`, `mmCNV_*`.
  - Hotplug / interrupt / I2C support: `mmDC_HPD_*`, `mmDISP_INTERRUPT_STATUS*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`.
  - XDMA transport: `mmXDMA_*`, including master/slave pipe/channel register banks.

- Configuration patterns worth noting:
  - Repeated aliasing is pervasive: a generic name and many per-instance names share the same semantic register class but differ by base offset, e.g. `mmUNIPHY_*` vs `mmBPHYC_UNIPHYn_*`, `mmBLND*`, `mmDCFE*`, `mmXDMA_MSTR_PIPE*`, `mmXDMA_SLV_CHANNEL*`.
  - Some addresses are intentionally shared by multiple symbolic names for indexed/data-port usage, e.g. `mmGRPH8_IDX` and `mmGRPH8_DATA` both `0xf3`, `mmATTRX/mmATTRDW/mmATTRDR` all `0xf0`, `mmIMMEDIATE_COMMAND_OUTPUT_INTERFACE*` aliases.
  - `mm*` names denote direct register offsets; `ix*` names denote index values written through an index/data aperture.

- Dependencies and integration role:
  - The file depends only on the C preprocessor in the visible chunk.
  - Its integration role is ABI-like: driver code elsewhere can use these constants to perform exact register reads/writes against DCE 11.0 hardware blocks without hardcoding raw numbers.

- Risks:
  - This file has no validation layer; a wrong constant or wrong register family selection becomes silent hardware misprogramming.
  - Alias-heavy naming increases the chance of confusing indexed-register selectors with MMIO offsets, or generic names with per-instance ones.
  - Large repeated banks (`UNIPHY`, `AZALIA`, `XDMA`, `BLND`, `DCFE`) make off-by-one-instance mistakes easy during manual maintenance or review.
  - Because this is effectively hardware ABI, even cosmetic-looking edits can break bring-up, power management, display timing, or audio routing.

- Study notes:
  - Read this as a hardware map, not as logic.
  - Group symbols by subsystem first, then by replication pattern (`0..5`, `0..8`, pipe/channel/endpoint suffixes).
  - Pay attention to index/data pairs and same-address aliases; those encode access method, not duplicate functionality.
  - For later research, the most behaviorally important clusters in this chunk are PLL/UNIPHY clocking, AZALIA audio endpoint programming, DPG/DMIF arbitration, DCFE/BLND/CRTCV timing pipeline, and XDMA transport.
