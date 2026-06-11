# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8188.c

Source group: `group-003004-55d4c5962e8f`
Grouped report: `Docs/researches/groups/group-003004-55d4c5962e8f_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8188.c`
- Purpose: Paris-style MT8188 pinctrl driver with multi-base register maps, per-pin pull-type policy, advanced drive-strength ranges, and explicit `TDSEL`/`RDSEL` control tables.
- Important symbols/config: `mt8188_pin_*_range[]` tables cover mode/dir/di/do, SMT/IES, `TDSEL`, `RDSEL`, `PUPD`, `R0`, `R1`, `PU`, `PD`, normal drive, advanced drive, and `RSEL`. `mt8188_pin_rsel_val_range[]` maps 3-bit RSEL codes for pins `53`-`68` and `175`-`176` to pull resistor values. `mt8188_pull_type[]` mixes plain `PU/PD`, `PUPD_R1R0`, and `PU/PD + RSEL` pins. `mt8188_data` wires all this into Paris callbacks with `nfuncs = 8`.
- Dependencies/integration: depends on `pinctrl-paris.h`, SoC pin definitions from `pinctrl-mtk-mt8188.h`, and 5 named base blocks (`iocfg0`, `iocfg_rm`, `iocfg_lt`, `iocfg_lm`, `iocfg_rt`). Device-tree binding is `"mediatek,mt8188-pinctrl"`, probe is `mtk_paris_pinctrl_probe`, and PM uses `mtk_paris_pinctrl_pm_ops`.
- Risks: this is the densest table set in the group, so maintenance risk is dominated by table drift and feature mismatches across `pull_type`, `RSEL`, and advanced-drive ranges. Because `RDSEL` uses 6-bit widths for some pins and 2-bit widths for others, reviewers have to treat field width as data, not as a global invariant. The driver struct omits a trailing comma after `.pm = ...`; that is valid C, but easy to touch incorrectly during edits.
- Study notes: if studying MT8188 behavior, start with `mt8188_data`, then `mt8188_pull_type[]`, then the specific field family you care about. `TDSEL`/`RDSEL` and `RSEL` together show how newer SoCs expose much finer IO tuning than the earlier legacy drivers.
