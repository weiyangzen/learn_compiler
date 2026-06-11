# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common-v2.c

Source group: `group-003006-50b91773e2a9`
Grouped report: `Docs/researches/groups/group-003006-50b91773e2a9_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common-v2.c`
Purpose: Shared MediaTek pinctrl/pinconf library for the newer register-field-driven driver family. It abstracts per-pin register lookup, pin bias/drive programming, and EINT integration from SoC table data.

Important symbols/configuration: `struct mtk_drive_desc` and `mtk_drive[]` encode current ranges for drive groups. `mtk_hw_pin_field_lookup()` is the core interpreter of `mtk_pin_field_calc` tables; it binary-searches a field range, computes base/offset/bit position/mask, and handles fields that span register boundaries via `next`. `mtk_hw_set_value()` / `mtk_hw_get_value()` are the central accessors used by SoC drivers. Bias helpers are split across revision styles: plain `PU/PD`, `PULLEN/PULLSEL`, `PUPD/R0/R1`, and `PU/PD+RSEL`, with `mtk_pinconf_bias_set_combo()` / `get_combo()` selecting per-pin behavior via `pull_type`. Advanced helpers include raw drive access and `adv_pull` / `adv_drive` programming. `mtk_build_eint()` maps extra EINT register bases from DT `reg-names` and wires `mtk_eint_do_init()`.

Dependencies: Uses `mtk-eint.h`, `pinctrl-mtk-common-v2.h`, MMIO accessors, OF APIs, and shared debounce tables referenced by SoC descriptors. Exported functions are intended for SoC-specific drivers and potentially other MediaTek pinctrl modules.

Integration role: This is the execution engine behind data-driven newer SoCs such as MT8196. SoC files provide field tables and callbacks; this file provides the logic that interprets them.

Risks: `mtk_hw_pin_field_lookup()` assumes each field range array is sorted by pin range because it uses binary search; unsorted SoC tables will fail subtly. `pfd->mask = (1 << c->x_bits) - 1` is unsafe if `x_bits` ever reached 32, though visible callers stay below that. Several helpers degrade from one pull model to another; mismatched `pull_type` and actual register support can produce confusing `-ENOTSUPP` or fallback behavior.

Study notes: This file is the key to understanding newer MediaTek pinctrl drivers. Follow the path `SoC table -> field lookup -> hw_set/get -> bias/drive helper`. The virtual-GPIO EINT support is also important: pins can expose EINT numbers without a real GPIO function.
