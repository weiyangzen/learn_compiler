# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8ulp.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8ulp.c`
- Purpose: i.MX8ULP support with shared mux/config register semantics and custom GPIO-direction programming.
- Important symbols/configuration: Mirrors `imx7ulp.c` closely: `BM_OBE_ENABLED`, `BM_IBE_ENABLED`, `BM_MUX_MODE`, `BP_MUX_MODE`, plus `imx8ulp_pmx_gpio_set_direction()`; `imx8ulp_pinctrl_info` sets `ZERO_OFFSET_VALID | SHARE_MUX_CONF_REG`, `gpio_set_direction`, `mux_mask`, and `mux_shift`.
- Dependencies/integration: OF match is `"fsl,imx8ulp-iomuxc1"`; module metadata is exported.
- Risks/study notes: This is another behavior-rich file where register bit definitions matter more than the static table alone. It is a good comparison point for studying how ULP families diverge from older i.MX MMIO conventions.
