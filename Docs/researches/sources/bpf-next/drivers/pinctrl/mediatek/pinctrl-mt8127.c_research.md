# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8127.c

Source group: `group-003004-55d4c5962e8f`
Grouped report: `Docs/researches/groups/group-003004-55d4c5962e8f_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8127.c`
- Purpose: legacy MediaTek pinctrl description for MT8127, built around `mtk_pinctrl_devdata` and registered via `mtk_pctrl_common_probe`.
- Important symbols/config: `mt8127_drv_grp` defines 3 drive-strength classes; `mt8127_pin_drv` maps many individual pins to drive-control registers and group classes; `mt8127_spec_pupd`, `mt8127_ies_set`, and `mt8127_smt_set` describe the pins that need special pull-up/down, input-enable, or Schmitt-trigger register handling. Core register layout is encoded in `mt8127_pinctrl_data` with offsets like `.dir_offset = 0x0000`, `.pinmux_offset = 0x0600`, and one `type1` pin at `143`.
- Dependencies/integration: depends on `pinctrl-mtk-common.h`, SoC pin definitions from `pinctrl-mtk-mt8127.h`, DT binding constants from `mt65xx.h`, and the generic helper callbacks `mtk_pctrl_spec_pull_set_samereg` / `mtk_pconf_spec_set_ies_smt_range`. Device-tree integration is through `"mediatek,mt8127-pinctrl"`.
- Risks: almost all behavior is table-driven and hand-maintained; sparse pin coverage in `mt8127_pin_drv` and special-case arrays means off-by-one or omitted-pin mistakes are hard to detect locally. The EINT block is configured for `ap_num = 143`, so pin-count or numbering mismatches would surface indirectly.
- Study notes: this is a representative “pre-Paris” MediaTek driver: small amount of code, large static register tables, and all SoC differentiation funneled through one `mtk_pinctrl_devdata` instance.
