# Research: sources/bpf-next/drivers/pinctrl/samsung/pinctrl-samsung.c

Source group: `group-003057-a1671439f6aa`
Grouped report: `Docs/researches/groups/group-003057-a1671439f6aa_research.md`

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-samsung.c`
- Purpose: generic Samsung pinctrl/pinmux/pinconf/gpio platform driver shared by Exynos, S3C64xx, and related SoCs.
- Important symbols: DT mapping helpers (`samsung_dt_node_to_map`, `samsung_dt_subnode_to_map`) translate `samsung,pins`, `samsung,pin-function`, and config properties into `pinctrl_map`; pinmux/pinconf/gpio ops implement register read-modify-write using bank metadata; `samsung_pinctrl_get_soc_data()` instantiates runtime banks from SoC descriptor tables.
- Probe flow: `samsung_pinctrl_probe()` resolves SoC data from `of_match` plus `pinctrl` alias ID, maps up to two MMIO resources, initializes optional retention and `pclk`, registers pinctrl/gpio, calls SoC-specific EINT init hooks, then enables the controller.
- Power management: generic suspend/resume save per-bank registers for banks with powerdown config and then delegate to SoC callbacks for EINT state or wake-mask programming; retention enable/disable is bracketed around the PM callbacks.
- Risks and study notes: return values from `ctrl->eint_gpio_init()` and `ctrl->eint_wkup_init()` are ignored, so IRQ setup failures may not abort probe; DT function/group creation is driven only by visible child nodes and alias numbering, making DT shape and `pinctrl` aliases part of the effective interface.
