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
