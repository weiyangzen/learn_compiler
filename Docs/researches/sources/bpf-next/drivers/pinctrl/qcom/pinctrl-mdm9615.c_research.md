# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-mdm9615.c

Source group: `group-003027-74ce58da5754`
Grouped report: `Docs/researches/groups/group-003027-74ce58da5754_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-mdm9615.c`
- SoC-specific TLMM driver for MDM9615 with 88 GPIO pins and a relatively small mux surface: GSBI, SDC2, audio, LCDC, and `ps_hold`.
- `PINGROUP()` here differs from newer TLMM layouts: register spacing is `0x10 * id`, interrupt target routing uses a separate `intr_target_reg`, `intr_ack_high = 1`, and interrupt detection width is 1 bit. That matters because the generic backend will fall back to software-emulated dual-edge handling.
- Function registration is intentionally sparse. `enum mdm9615_functions` includes `msm_mux_NA`, and most groups are `PINGROUP(..., NA, ...)`, meaning the driver exposes many GPIO-only pads while only a handful of alternate functions are actually modeled.
- Integration is minimal: `mdm9615_pinctrl` sets `.ngpios = 88`, `mdm9615_pinctrl_probe()` delegates to `msm_pinctrl_probe()`, and OF binding is `"qcom,mdm9615-pinctrl"`.
- Risks: the many `NA` entries make the file easy to keep incomplete without obvious errors; there is no wakeirq map; and any consumer expecting unsupported muxes will simply have no representation here. Study note: compare this with newer SoCs to see how older TLMM blocks used separate interrupt target registers.
