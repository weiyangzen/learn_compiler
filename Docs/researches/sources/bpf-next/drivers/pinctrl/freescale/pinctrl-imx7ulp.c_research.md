# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx7ulp.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx7ulp.c`
- Purpose: i.MX7ULP pinctrl support with a real SoC-specific GPIO-direction hook, not just static metadata.
- Important symbols/configuration: `BM_OBE_ENABLED`, `BM_IBE_ENABLED`, `BM_MUX_MODE`, and `BP_MUX_MODE` describe bit layout in shared mux/config registers; `imx7ulp_pmx_gpio_set_direction()` flips input/output bits in `pin_reg->mux_reg`; `imx7ulp_pinctrl_info` sets `.flags = ZERO_OFFSET_VALID | SHARE_MUX_CONF_REG`, `.gpio_set_direction`, `.mux_mask`, and `.mux_shift`.
- Dependencies/integration: Matches `"fsl,imx7ulp-iomuxc1"` and still relies on generic `imx_pinctrl_probe()` for most behavior. `readl()`/`writel()` are used directly against the core-provided `ipctl->base`.
- Risks/study notes: This is one of the more behavior-rich files in the set. `mux_reg == -1` is explicitly treated as invalid, so offset-to-register mapping in the common core is critical.
