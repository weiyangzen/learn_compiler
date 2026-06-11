# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6878.c

Source group: `group-003002-e202e13aaa07`
Grouped report: `Docs/researches/groups/group-003002-e202e13aaa07_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6878.c`
Purpose: large MT6878 pinctrl data file mapping a modern MediaTek SoC with multiple IO config regions, advanced drive settings, resistor selection, and mixed pull-control styles.

Important symbols/configuration: 10 base names (`gpio`, `iocfg_bl`, `iocfg_bm`, `iocfg_br`, `iocfg_bl1`, `iocfg_br1`, `iocfg_lm`, `iocfg_lt`, `iocfg_rm`, `iocfg_rt`). Tables cover mode/dir/DI/DO, IES/SMT, PU/PD, `PUPD`+`R0`+`R1`, standard drive strength, advanced drive strength (`DRV_ADV`), and resistor selection (`RSEL`). `mt6878_pull_type[]` classifies pins into `MTK_PULL_PU_PD_TYPE`, `MTK_PULL_PU_PD_RSEL_TYPE`, or `MTK_PULL_PUPD_R1R0_TYPE`. `mt6878_data` enables `nfuncs = 8`, explicit `eint_pins_mt6878`, combo bias helpers, and advanced drive helpers.

Dependencies: `pinctrl-mtk-mt6878.h` for pins/EINT data/debounce table, `pinctrl-paris.h` for core logic and PM ops.

Integration role: matched as `mediatek,mt6878-pinctrl`; this is the hardware-description layer that tells the generic Paris driver how to program every exposed pin capability.

Risks: the control model is heterogeneous and dense; correctness depends on `pull_type[]`, `DRV_ADV`, and `RSEL` tables staying in sync. The register calc table maps `PINCTRL_PIN_REG_SR` to `mt6878_pin_dir_range`, which is unusual and worth verifying during deeper study because it does not expose a dedicated slew-rate table here.

Study notes: study this alongside the common bias/adv-drive helper code first; otherwise the distinction between `PU/PD`, `PUPD/R0/R1`, and `RSEL` pins is hard to reason about from tables alone.
