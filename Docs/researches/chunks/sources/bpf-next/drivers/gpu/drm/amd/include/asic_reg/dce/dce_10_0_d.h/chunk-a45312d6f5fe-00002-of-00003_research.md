## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`

This chunk is a partial register-address map for AMD DCE 10.0 display hardware. It contains only `#define` constants mapping symbolic register names to MMIO offsets, with heavy replication across hardware instances (`DCP0..5`, `DIG0..6`, `DP0..6`, `FMT0..5`, `LB0..5`, etc.). There is no executable logic here; the file’s purpose is to give low-level driver code stable numeric register IDs for programming display blocks.

Important visible symbol groups:
- `mmDCP*`: display pipe/color path registers such as gamut remap (`GAMUT_REMAP_*`), spatial dithering, cursor control/address/position, DC LUT access, regamma LUT programming, CRC/debug, stereo/flip, alpha, and graphics XDMA underflow handling.
- `mmDIG*` / `mmHDMI*` / `mmAFMT*` / `mmTMDS*` / `mmLVDS*`: digital output frontend/backend, HDMI packet/infoframe/audio transport, TMDS control/debug, and lane enable/test hooks.
- `mmDMCU*`: display microcontroller control, firmware RAM access, interrupt routing, and host/uC communication mailboxes.
- `mmDP*` / `mmDP_AUX*`: DisplayPort main-link, training, MSA, secondary packet/audio timing, debug, and AUX channel transaction/DPHY/GTC sync registers.
- `mmFBC*`: frame-buffer compression control/debug/status.
- `mmFMT*`: formatter block clamp, force-output, bit-depth/dither, CRC, and debug registers.
- `mmLB*` / `mmLBV*`: line buffer format, timing, keyer, urgency/buffer status, MVP-related flip/debug.
- `mmSCL*` / `mmSCLV*`: scaler coefficient RAM, tap/filter/ratio/init/update/viewport/overscan/debug registers.
- `mmCOL_MAN*`, `mmINPUT_CSC_*`, `mmOUTPUT_CSC_*`, `mmGAMMA_CORR_*`: color-management, CSC, prescale, denorm clamp, gamma-correction programming.
- `mmUNP_*`: unpacked graphics surface addressing, pitch/window/update/CRC/debug.
- Legacy/VGA-style `mm*` and `ix*` indices near the end: sequencer/CRTC/graphics/attribute/VGA control registers.

Dependencies and integration role:
- This header depends on consumers knowing the register access mechanism; this chunk provides offsets only, not accessors, bitfields, or semantics.
- The repeated per-instance naming pattern is important: generic aliases (`mmCUR_CONTROL`) are paired with explicit instance aliases (`mmDCP0_CUR_CONTROL`, `mmDCP1_CUR_CONTROL`, etc.), which lets higher-level code choose either a default block or a specific hardware pipe.
- `ix*` symbols are indexed subregister/debug selectors rather than flat MMIO addresses, so callers must use the correct indirect-register path when programming them.

Risks and maintenance notes:
- The main risk is using the wrong instance-specific define; many blocks differ only by prefix and offset stride.
- Address-only headers are easy to misuse without matching field-mask headers; this chunk does not expose bit definitions, valid ranges, sequencing requirements, or side effects.
- Several registers relate to firmware RAM, training, CRC/debug, and surface addresses; incorrect programming here would be high impact for display bring-up and hard to debug.
- The file is repetitive and likely machine-generated; manual edits would be error-prone, especially around replicated channel offsets.

Study notes:
- Read this as a hardware block inventory more than as code.
- Group symbols by subsystem when tracing driver behavior: DCP/color path, DIG/HDMI/TMDS output, DP/AUX link, FMT/LB/SCL post-processing, DMCU firmware, and legacy VGA.
- When following call sites, watch for whether code uses generic names, per-instance names, or indirect `ix*` debug selectors; that usually reveals the register programming model.
