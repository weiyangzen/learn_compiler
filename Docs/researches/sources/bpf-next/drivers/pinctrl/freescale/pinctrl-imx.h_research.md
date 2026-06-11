# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx.h

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx.h`
Defines the shared i.MX data model: per-pin parsed representations (`imx_pin_mmio`, `imx_pin_scu`, `imx_pin_reg`, `imx_pin`), controller runtime state (`imx_pinctrl`), and SoC descriptor callbacks/flags in `imx_pinctrl_soc_info`. This header is the contract between common code and SoC frontends/SCU variants; the main study point is the meaning of `SHARE_MUX_CONF_REG`, `ZERO_OFFSET_VALID`, `IMX_USE_SCU`, since they change DT parsing and register programming behavior materially.
