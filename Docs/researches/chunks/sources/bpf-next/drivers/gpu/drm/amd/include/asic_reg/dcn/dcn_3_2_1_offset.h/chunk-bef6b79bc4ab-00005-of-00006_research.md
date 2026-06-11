## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

This chunk is a hardware register offset header for AMD DCN 3.2.1 display blocks. It contains only preprocessor `#define` constants mapping symbolic register names to numeric offsets plus companion `_BASE_IDX` values. The visible portion starts mid-file around DIG4 HDMI/TMDS registers and continues through DIO, DCIO, UNIPHY, panel power sequencing, DSC, and HPO DP/HDMI stream encoder register groups.

Important symbol patterns:
- `regDIG4_*`: HDMI ACR, AFMT, DIG backend, and TMDS control/status offsets around `0x24ab`-`0x24e6`.
- `regAFMT0_` through `regAFMT5_`: audio formatter packet, infoframe, CRC, ramp, status, source, and memory power registers.
- `regVPG0_` through `regVPG9_`: generic packet, ISRC, MPEG info, status, and memory power registers.
- `regDME0_` through `regDME9_`: DME control and memory control registers.
- `regDP_AUX0_` through `regDP_AUX4_`: AUX control, software/LS status/data, DPHY control/status, GTC sync, wake control.
- `regDC_I2C_*`: I2C/DDC arbitration, status, speed/setup, transactions, data, EDID detection, read interrupt.
- `regDIO_*`, `regDCIO_*`, `regDC_GPIO_*`: display I/O clocking, link control, GPIO/DDC/HPD/AUX pad controls, soft reset, memory power.
- `regDCIO_UNIPHY[0-4]_UNIPHY_MACRO_CNTL_RESERVED[0-57]`: dense reserved UNIPHY macro control address ranges.
- `regPANEL_PWRSEQ_*`, `regBL_PWM_*`: panel power sequencing and backlight PWM controls.
- `regDSCC[0-3]_`, `regDSCCIF[0-3]_`, `regDSC_TOP[0-3]_`: DSC configuration, PPS registers, status, errors, rate buffer fullness, memory power, debug.
- `regHPO_*`, `regDP_STREAM_ENC[0-3]_`, `regAPG[0-3]_`, `regDP_SYM32_ENC[0-3]_`: high-performance output, DP stream/audio packet generation, and 32-symbol DP encoder controls.

Configuration is encoded as constants rather than data structures. Comments mark `addressBlock` names and base addresses; the macros then expose register offsets and `_BASE_IDX` selectors. Most visible registers use `_BASE_IDX 2`; HPO top/stream mapper and HDMI stream encoder AFMT/VPG/DME5 use `_BASE_IDX 3`.

Dependencies are purely C-preprocessor level in this chunk. Consumers are expected to include this header and pass these symbolic offsets/base indices to lower-level AMD DRM register access helpers, but those helpers are not visible here.

Integration role: this file is part of the hardware ABI boundary between the driver and DCN 3.2.1 display hardware. The constants let higher-level display, audio, AUX/I2C, DSC, GPIO, panel power, and DP/HDMI encoder code refer to registers by stable names instead of raw offsets.

Risks:
- Any incorrect offset or `_BASE_IDX` can target the wrong MMIO register, causing display, audio, AUX/I2C, power sequencing, or link-training failures.
- The repetitive generated-style layout makes copy/paste or generation drift hard to spot in review.
- Macros are untyped and globally visible, so name collisions or accidental misuse are compile-time-light but hardware-impacting.
- This chunk is partial; surrounding include guards, generation metadata, and related mask/shift definitions are not visible.

Study notes: read register groups by block and instance number. Many blocks repeat with fixed offset strides, e.g. AFMT/VPG/DME instances for DIG0-DIG4 and HPO stream encoders. For binary/tooling work, treat these names and values as hardware contract data: preserve exact hex values, suffixes, and `_BASE_IDX` pairing.
