# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6779.c

Source group: `group-003002-e202e13aaa07`
Grouped report: `Docs/researches/groups/group-003002-e202e13aaa07_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6779.c`
Purpose: MT6779-specific pinctrl register map for the common MediaTek Paris pinctrl implementation.

Important symbols/configuration: mode/dir/DI/DO are described in regular 32-pin register chunks; feature tables cover IES, SMT, pull-up, pull-down, drive strength, and advanced pull state (`PUPD`, `R0`, `R1`). `mt6779_pinctrl_register_base_names[]` names 8 register blocks (`gpio`, `iocfg_rm`, `iocfg_br`, `iocfg_lm`, `iocfg_lb`, `iocfg_rt`, `iocfg_lt`, `iocfg_tl`). `mt6779_eint_hw` exposes `ap_num = 195` and uses `debounce_time_mt2701`. `mt6779_data` enables `ies_present`, combo bias helpers, raw drive helpers, and advanced pull helpers.

Dependencies: `pinctrl-mtk-mt6779.h` for pin descriptors/debounce table, `pinctrl-paris.h` for generic register decoding and probe path.

Integration role: SoC descriptor matched by `mediatek,mt6779-pinctrl`, then handed to `mtk_paris_pinctrl_probe` via `.data` in OF match.

Risks: the pin feature model is uneven; some pins participate in PU/PD/PUPD/R0/R1 and others do not, so board code must rely on actual supported controls. The debounce table reuse from `mt2701` is intentional in code but worth validating against hardware docs when studying behavior.

Study notes: compare with MT6765 to see the same Paris pattern with different base naming and fewer exposed controls (`TDSEL`/`RDSEL` are not present here).
