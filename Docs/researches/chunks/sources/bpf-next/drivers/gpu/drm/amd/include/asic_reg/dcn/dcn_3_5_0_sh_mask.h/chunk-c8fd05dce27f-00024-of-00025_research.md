## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a generated AMD DCN 3.5 register field header. It contains only preprocessor constants: `*_SHIFT` bit positions and `*_MASK` bit masks for display hardware MMIO registers. There are no functions, types, includes, or executable logic visible here.

Important symbol groups visible:

- `MPCC_MCM3_*`: 1D LUT RAMB region layout for regions 22-33 plus memory power control fields for shaper, 3D LUT, and 1D LUT memories.
- `OTG0`-`OTG3_*`: timing-generator fields for v-count stop, DLPC resync/snapshot, CRC window readback, long-vblank status, and DRR count tracking.
- `DP0`-`DP4_*`: DisplayPort MSA transmission enable, MSE SAT encryption/status fields, ALPM scrambled-zero controls, and stream/link symbol counters.
- `DIG0`-`DIG4_*`: digital front-end/back-end clock, reset, enable, FIFO, HDMI/Dolby Vision, and TMDS format controls.
- `AFMT0`-`AFMT5_*`, `AZALIA_*`, `AZF0ENDPOINT*`: audio/ACP packet and audio codec endpoint fields.
- `DIO_*`, `DIO_DPIA_MUX*`, `DPIA_MU_*`: display I/O status, clock gating, PSP interrupt, DPIA muxing, DPIA microcontroller clocks/resets, TPI credit/status, interrupts, timing reference, and perf counters.
- `UNIPHY[A-E]_*`, `DC_GPIO_*`, `PWRSEQ*_*`: PHY channel enables, GPIO drive/impedance fields, and power-sequencer GPIO drive controls.
- `DSCC0`-`DSCC3_*`, `DSC_TOP0`-`DSC_TOP3_*`: DSC/DSCC config, interrupt, debug, and dynamic clock-gating fields.
- `HDMI_*`: HDMI link encoder, FRL encoder, stream encoder FIFO/status, TB encoder packet scheduling, ACR, metadata, CRC, encryption, timing, buffer, and memory-power fields.
- `DP_STREAM_ENC*`, `DP_SYM32_ENC*`, `DP_DPHY_SYM320/321_*`: DP stream/symbol encoder FIFO, MSA, symbol count, encryption, SAT VC status, and error/status fields.
- `DLPC_*`: DLPC enable/trigger/status counters and snapshot/power-up/resync values.

Dependencies are implicit: this header is meant to be included by AMD DRM/DCN register programming code that writes and reads hardware registers using matching register-address definitions. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the mask for extracting or setting that field.

Integration role is hardware-contract data. These constants let driver code compose register values without hard-coded bit literals. Instance prefixes such as `OTG0`, `DP3`, `DIG4`, `DPIA_PORT2`, and `DSC_TOP1` map repeated hardware blocks to per-instance field definitions.

Risks and cautions:

- The chunk starts and ends mid-file; the first and last visible lines are incomplete context, so do not treat this as a complete header.
- Macro spelling is part of the API. Visible names include likely hardware-generated spellings such as `OTG_DRR_CONTOL2`; callers must use the exact generated name.
- Many masks use high bits such as `0x80000000L`; type width/sign behavior matters in low-level C expressions.
- Because this is generated register data, manual edits are risky unless checked against the hardware register source.
- Repeated blocks are nearly identical but instance-specific; copy/paste mistakes across `DPn`, `DIGn`, `OTGn`, or `DPIA_PORTn` fields could silently program the wrong hardware path.

Study notes: read this file as a bitfield map, not as normal logic. Group by hardware prefix first, then pair each `__SHIFT` with its corresponding `_MASK`. For register writes, the usual pattern is to clear `MASK`, shift the field value by `SHIFT`, then apply the mask before OR-ing into the register value.
