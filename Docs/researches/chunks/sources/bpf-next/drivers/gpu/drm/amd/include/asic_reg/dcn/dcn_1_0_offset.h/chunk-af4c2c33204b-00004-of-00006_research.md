## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

This chunk is a register-offset definition table for DCN 1.0 display hardware. It is declarative only: `#define` macros map symbolic register names to MMIO offsets, with companion `*_BASE_IDX` macros. The visible portion covers DisplayPort AUX engines, DIG front/back-end and HDMI/AFMT blocks, DP link/PHY/secondary-packet blocks, and shared DCIO/UNIPHY/backlight control registers.

Important symbols and structure:
- `mmDP_AUX{2..6}_*` plus trailing `DP_AUX1_*`: AUX channel control/status/data/DPHY/GTC-sync registers for multiple AUX instances.
- `mmDIG{0..6}_*`: per-DIG output blocks with FE/BE control, HDMI packetization, AFMT audio/infoframe/CRC state, TMDS control, lane enable, and versioning.
- `mmDP{0..6}_*`: per-DP encoder/link blocks with link control, pixel format/MSA/timing, DPHY training/scrambling/CRC, fast training, secondary packet framing/audio timestamping, MSE/MSO/DSC, and DB/VBID misc control.
- `mmDC_*`, `mmUNIPHY*_*`, `mmBL_PWM_*`, `mmDCIO_*`: shared DCIO fabric, reference clocks, PHY channel crossbar/link control, LVTM/backlight power sequencing, impedance calibration, semaphores, and USB-C flip selection.
- `// addressBlock:` and `// base address:` comments document grouping and per-instance base regions; offsets inside each repeated block advance in highly regular patterns.

Dependencies and integration role:
- This header is consumed by low-level AMD DRM/display code that performs register programming; by itself it provides names and numeric offsets only.
- It likely pairs with separate bitfield/mask headers and register access helpers; this file does not define field layouts or accessors.
- The repeated `*_BASE_IDX 2` values suggest an external register-addressing macro or table layout expects both an offset and a base-index selector.

Risks:
- The file appears machine-generated; manual edits are high risk because correctness depends on exact numeric continuity across many replicated instances.
- Repetition makes copy/paste or regeneration mistakes hard to spot; a single bad offset would silently target the wrong hardware register.
- This chunk is partial: it starts mid-definition and ends with a truncated `mmDC_GPIO_GENERIC_MASK`, so any study or validation needs neighboring chunks for full block boundaries.
- Comments such as `base address: 0x400` are descriptive only; consumers use the `#define` values, so comment/value drift would be misleading.

Study notes:
- Read it by subsystem, not linearly: AUX, DIG/HDMI/AFMT, DP link/PHY, then DCIO/shared PHY.
- The per-instance strides are consistent (`DIG0` to `DIG1`, `DP0` to `DP1`, etc.), which is useful for sanity-checking generated tables.
- `DIGx` and `DPx` blocks expose the display pipeline layering clearly: generic digital output/HDMI audio formatting on one side, DisplayPort link training and packet transport on the other.
- The shared DCIO section is where board-level routing/power/PHY calibration concerns surface, especially `UNIPHY*`, `IMPCAL`, backlight PWM, semaphores, and USB-C orientation selection.
