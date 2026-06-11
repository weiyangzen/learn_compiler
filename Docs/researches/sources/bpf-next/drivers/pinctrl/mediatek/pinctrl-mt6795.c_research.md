# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6795.c

Source group: `group-003002-e202e13aaa07`
Grouped report: `Docs/researches/groups/group-003002-e202e13aaa07_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6795.c`
Purpose: MT6795 pinctrl description for the Paris backend, with older-style pull configuration and more explicit per-subsystem pad handling.

Important symbols/configuration: `PIN_FIELD15`/`PIN_FIELD16`/`PINS_FIELD16` change the register packing assumptions from newer 32-bit-per-bank layouts. Tables cover classic `PULLEN`/`PULLSEL` plus `PUPD`, `R0`, `R1`, drive strength, slew rate (`SR`), IES/SMT, DI/DO, mode, and direction. `mt6795_pull_type[]` assigns each pin either `MTK_PULL_PULLSEL_TYPE` or `MTK_PULL_PUPD_R1R0_TYPE`, which is central to bias handling. `mt6795_data` uses rev1 bias/drive helpers and advertises `nfuncs = 8`. `mt6795_eint_hw` sets `ports = 7`, `ap_num = 224`, `db_cnt = 32`.

Dependencies: `pinctrl-mtk-mt6795.h` for pin data, `pinctrl-paris.h` for framework logic and PM ops.

Integration role: this file is the SoC policy/configuration layer consumed by `mtk_paris_pinctrl_probe`; the platform driver also hooks sleep PM via `mtk_paris_pinctrl_pm_ops`.

Risks: the mixed pull model is easy to misuse; correctness depends on `pull_type[]` matching the per-pin register tables. Several comments group pins by function block (KROW, DPI, MSDC0-3), which helps auditing but also shows that many pads use bespoke control registers.

Study notes: this file is a good reference for older MediaTek SoCs where pull control is not uniformly `PU/PD`-based and where rev1 helper paths matter.
