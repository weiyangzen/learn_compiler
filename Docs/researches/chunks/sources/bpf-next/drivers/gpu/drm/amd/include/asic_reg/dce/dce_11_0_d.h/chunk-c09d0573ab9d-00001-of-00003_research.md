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
