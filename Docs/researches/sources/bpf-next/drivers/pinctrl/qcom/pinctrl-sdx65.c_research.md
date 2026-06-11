# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdx65.c

Source group: `group-003032-76ebea2cb16c`
Grouped report: `Docs/researches/groups/group-003032-76ebea2cb16c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdx65.c`
- Purpose: SDX65 TLMM description, structurally similar to SDX55 but extended with a dedicated `UFS_RESET` pin group, a GPIO wakeirq/PDC map, and a different DT binding string `qcom,sdx65-tlmm`.
- Important symbols/configuration: `PINGROUP` uses `REG_BASE + REG_SIZE * id`; `SDC_QDSD_PINGROUP` describes SDC pins; `UFS_RESET` defines a GPIO-like output-only special pin; `sdx65_pdc_map` maps GPIO numbers to wake IRQ lines; `sdx65_pinctrl` sets `ngpios = 109`, which includes `UFS_RESET`.
- Dependencies/integration: same `pinctrl-msm.h` common layer as SDX55, but integration also depends on the wakeirq map being consumed correctly by the shared Qualcomm pinctrl core.
- Risks: manual wakeirq tables are fragile because a single wrong pair changes suspend/wakeup behavior; many mux options are duplicated across alternative pin locations, so reviewers need to correlate `*_groups[]` with per-pin `PINGROUP` rows; `REG_BASE` is currently `0x0`, so it is a cosmetic abstraction rather than a behavioral one.
- Study notes: compared with SDX55, this file adds `qlink2_*`, `sdc1_tb`, and more explicit atest character variants; the special pins are index-aligned here (`[108] = UFS_RESET`, `[109]..[112] = SDC1_*`), so this is a useful reference when checking other modem-family drivers.
