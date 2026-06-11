## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

This chunk is a register-offset map for AMD DCN 1.0 display hardware. It contains only preprocessor constants: `mm*` macros for MMIO-style register offsets and `ix*` macros for indexed register spaces. The file’s role is ABI-like: driver code uses these symbolic offsets when programming display GPIO, PHY/PLL blocks, VGA legacy registers, ZCAL, and Azalia/HD-audio sideband registers.

Important symbols and layout visible here:
- DC GPIO block around `0x28c8`-`0x291a`: `mmDC_GPIO_*` covers generic GPIO, DVO data, `DDC1`-`DDC6`, `DDCVGA`, `SYNCA`, `GENLK`, `HPD`, `PWRSEQ`, I2C pad, I2S/SPDIF, AUX control, pullups, and pad strengths. These are the control points for display connector sideband lines.
- PHY/AUX/DVO support: `mmPHY_AUX_CNTL`, `mmDVO_*`, `mmDC_GPIO_AUX_CTRL_*`, `mmDC_GPIO_RXEN`, `mmDC_GPIO_PULLUPEN` expose low-level electrical/control registers tied to display link bring-up.
- UNIPHY / COMBOPHY banks 0-3: repeated families such as `mmDCIO_UNIPHY{0..3}_UNIPHY_MACRO_CNTL_RESERVED*`, `mmDC_COMBOPHYCMREGS{0..3}_COMMON_*`, `mmDC_COMBOPHYTXREGS{0..3}_*LANE{0..3}`, and `mmDC_COMBOPHYPLLREGS{0..3}_*`. The repeated base addresses (`0x0`, `0x360`, `0x6c0`, `0xa20`) show a banked hardware layout for four PHY instances.
- ZCAL and comparator control: `mmZCAL_MACRO_CNTL_RESERVED*`, `mmCOMP_EN_CTL`, `mmCOMP_EN_DFX`, `mmZCAL_FUSES`.
- Legacy VGA indexed registers: `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`.
- Azalia/HD-audio indexed spaces: `ixAZALIA_F2_CODEC_*`, `ixAUDIO_DESCRIPTOR*`, sink info indices, CRC result indices, and input endpoint indices. These appear tied to HDMI/DP audio codec programming and capability discovery.

Dependencies and integration:
- This header depends on consumers having register read/write helpers that know whether a symbol is direct MMIO (`mm*`) or an indexed register (`ix*`).
- The `_BASE_IDX` companions are uniformly `2` in this chunk, so calling code likely combines the offset with an external base-address table for the DCN block.
- It is meant to pair with other generated ASIC-reg headers not shown here, especially bitfield/shift/mask definitions; this file gives addresses, not field encodings.

Risks and sharp edges:
- Many ranges are `RESERVED*`; they are named but semantically opaque here. Writing them without matching hardware documentation is high risk.
- Several namespaces alias the same numeric offsets under different block comments, especially UNIPHY vs COMBOPHY views. Correct interpretation depends on which hardware block the caller is targeting.
- This is effectively hardware ABI. Any wrong constant, wrong bank selection, or wrong indirect-index path can break link training, hotplug, DDC/I2C, or audio.
- The chunk ends mid-definition (`ixAZALIA_F2_CODEC_INPUT_PIN_CONTROL_RESPONSE_CO...`), so the audio input endpoint table is incomplete in this view.

Study notes:
- Read this as a generated address catalog, not hand-written logic.
- The repeated COMBOPHY patterns are useful: each PHY bank has common regs, per-lane TX regs for lanes 0-3, then PLL regs.
- GPIO naming hints at subsystem mapping: `DDC*` for display I2C, `HPD` for hotplug detect, `AUX` for DisplayPort AUX, `I2S_SPDIF` for audio pins.
- For any real debugging, pair these offsets with the matching field-definition header and the driver code that selects the correct bank/base.
