## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

**Purpose:** Partial generated-style AMD DCN 3.1.2 register bitfield header. It defines C preprocessor constants for hardware register field shifts and masks, used by display driver code to compose/read MMIO register values.

**Important symbols/configuration:** This chunk covers several display/DCIO register blocks: `UNIPHYC/D/E_*` link control and channel crossbar fields, `DCIO_SOFT_RESET`, generic GPIO/DDC/HPD/GENLK/AUX control registers, `PWRSEQ0_*` and `PWRSEQ1_*` panel power sequencing/backlight PWM fields, and `DSCC0_*`, `DSCCIF0_*`, `DSC_TOP0_*` Display Stream Compression fields. Many registers use the convention `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.

**Dependencies:** No functions, types, includes, or runtime code are visible. The file depends only on C preprocessing and is meant to be consumed by register access helpers elsewhere. The visible constants encode hardware ABI details, not portable logic.

**Integration role:** These defines are the bridge between symbolic driver code and DCN 3.1.2 register layouts. They likely pair with address headers and register read/write macros so display, GPIO, AUX/I2C, HPD detection, panel power sequencing, PWM backlight, DSC programming, and perf counter code can set fields without hard-coded bit positions.

**Risks:** The chunk starts and ends mid-file, with the first visible token truncated and the last `DC_PERFMON19_PERFCOUNTER_STATE` section incomplete. Because this is register ABI data, incorrect masks or shifts can cause hardware misprogramming. The `DSC_TOP0_DSC_DEBUG_CONTROL` definitions appear duplicated verbatim in the visible chunk. Full-width masks such as `0xFFFFFFFFL` and high-bit masks like `0x80000000L` should be handled carefully by consumers with the expected unsigned register width.

**Study notes:** Treat this as generated hardware-description data. Useful groups to study are the repeated GPIO register pattern (`*_MASK`, `*_A`, `*_EN`, `*_Y`), mirrored `PWRSEQ0`/`PWRSEQ1` panel timing and PWM controls, and the DSC PPS configuration registers, which pack many protocol parameters into 32-bit fields. The `addressBlock` comments are important landmarks for mapping constants back to hardware blocks.
