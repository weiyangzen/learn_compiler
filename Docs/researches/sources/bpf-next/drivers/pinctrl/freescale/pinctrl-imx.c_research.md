# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx.c

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx.c`
This is the common i.MX MMIO/SCU pinctrl engine: it parses DT groups/functions, registers generic pin groups/functions, programs mux and input-select registers for MMIO parts, and delegates SCU-specific config operations through callbacks in `imx_pinctrl_soc_info`. Important paths are `imx_dt_node_to_map()`, `imx_pmx_set_one_pin_mmio()`, `imx_pmx_set()`, `imx_pinconf_get/set[_mmio]`, `imx_pinctrl_parse_groups/functions()`, and `imx_pinctrl_probe()`; risks include direct radix-tree insertion instead of generic helpers, heavy ABI dependence on DT `fsl,pins` layout and pad ordering, and nuanced quirks like `SHARE_MUX_CONF_REG`, `ZERO_OFFSET_VALID`, and encoded “quirky” select-input fields.
