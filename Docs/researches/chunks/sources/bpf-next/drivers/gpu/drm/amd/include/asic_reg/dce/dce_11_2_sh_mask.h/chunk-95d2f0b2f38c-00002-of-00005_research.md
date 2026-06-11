## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`

This chunk is a pure preprocessor register-field map for AMD DCE 11.2 display hardware. It defines `*_MASK` and `*__SHIFT` constants for MMIO register bitfields, with no functions, structs, or executable logic. The visible span covers several hardware domains: GPIO/DDC/AUX/HPD/pad control, graphics plane (`GRPH_*`), cursor/LUT/color pipeline, digital encoder/TMDS/HDMI/AFMT audio, and DMCU microcontroller control.

Important symbol groups:
- GPIO and display I/O: `DC_GPIO_DDC[2-6]_MASK/A/EN/Y`, `DC_GPIO_DDCVGA_*`, `DC_GPIO_SYNCA_*`, `DC_GPIO_GENLK_*`, `DC_GPIO_HPD_*`, `DC_GPIO_PWRSEQ_*`, `DC_GPIO_AUX_CTRL_[0-2]`, `DC_GPIO_HPD_CTRL_[0-1]`, `PHY_AUX_CNTL`, `DC_GPIO_I2CPAD_*`. These describe pin muxing, pull/power settings, pad strengths, receive enables, AUX/HPD analog tuning, and hotplug/DDC wiring.
- Display pipe / graphics plane: `GRPH_CONTROL`, `GRPH_*SURFACE_ADDRESS*`, `GRPH_PITCH`, `GRPH_UPDATE`, `GRPH_FLIP_CONTROL`, `GRPH_DFQ_*`, `GRPH_INTERRUPT_*`, `GRPH_STEREOSYNC_FLIP`, `HW_ROTATION`, `GRPH_XDMA_*`, `GRPH_SURFACE_COUNTER_*`. These define framebuffer layout, tiling, flips, interrupts, compression, recovery, and DMA/underflow instrumentation.
- Color pipeline and cursor: `INPUT_CSC_*`, `OUTPUT_CSC_*`, `COMM_MATRIX*`, `DENORM_CONTROL`, `OUT_CLAMP_CONTROL_*`, `DEGAMMA_CONTROL`, `GAMUT_REMAP_*`, `REGAMMA_*`, `DC_LUT_*`, `DCP_SPATIAL_DITHER_CNTL`, `CUR_*`. These constants map the programmable color transforms, LUT packing, dithering, and hardware cursor state.
- Digital output / HDMI / audio: `DIG_FE_CNTL`, `DIG_BE_CNTL`, `DIG_*PATTERN*`, `DIG_FIFO_STATUS`, `TMDS_*`, `HDMI_*`, `AFMT_*`. These cover encoder frontend/backend routing, TMDS test/control patterns, HDMI packet generators, ACR/N/CTS values, InfoFrames, IEC60958 channel status, and AFMT audio packetization.
- Microcontroller and reserved areas: `DMCU_*` plus large runs of `*_RESERVED*` macros for DAC/UNIPHY/DCRX/DPHY macro control spaces. The reserved ranges still matter as fixed register layouts even though they have no named subfields.

Dependencies and integration role:
- This header depends only on the C preprocessor; its real dependency is on code that reads/writes hardware registers and combines these masks/shifts with register address definitions from companion ASIC headers.
- It is ABI/binary-tooling relevant because these constants encode exact hardware register layouts. Driver code, firmware-facing code, crash dumps, tracing, and register programming helpers rely on these values being exact.
- The `MASK`/`SHIFT` pairing strongly suggests use with standard read-modify-write idioms: extract with mask+shift, compose fields by shifting into masked positions.

Risks:
- This is almost certainly generated data; manual edits are high risk because a single wrong hex mask or shift silently misprograms hardware.
- The chunk is partial and starts mid-token (`IO_DDC2_MASK__...` lacks a visible `#define`), so this excerpt alone is not safe for standalone compilation analysis.
- Repetition increases copy/paste risk, especially in families like `DDC[2-6]`, `HPD[1-6]`, `REGAMMA_CNTL[A/B]_REGION_*`, and the many `*_RESERVED*` blocks.
- Reserved-register definitions should not be repurposed casually; they document address space occupancy, not supported semantics.

Study notes:
- Read this file as a schema, not logic: each register field is named `<REGISTER>__<FIELD>_MASK` plus `<REGISTER>__<FIELD>__SHIFT`.
- Group by subsystem when studying; the visible ordering moves from physical pads/GPIO into scanout/color blocks, then digital encoder/HDMI/audio, then DMCU.
- For reverse-tracing driver behavior, `GRPH_*`, `CUR_*`, `INPUT/OUTPUT_CSC_*`, `REGAMMA_*`, `HDMI_*`, `AFMT_*`, and `DMCU_*` are the highest-signal families in this chunk.
