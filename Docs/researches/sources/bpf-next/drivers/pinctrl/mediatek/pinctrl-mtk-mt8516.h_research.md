# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8516.h

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8516.h`
- Purpose: legacy MT8516 pin description table for the older MediaTek common pinctrl implementation.
- Important symbols: `mtk_pins_mt8516[]`, `struct mtk_desc_pin`, `PINCTRL_PIN`, `MTK_EINT_FUNCTION`, `MTK_FUNCTION`. Early entries are named `EINT0`…`EINT25`, then the table shifts into named peripheral pads and high-speed interface pins.
- Dependencies: uses `pinctrl-mtk-common.h` instead of Paris. The data shape matches the older MediaTek pinctrl ABI.
- Integration role: consumed by an MT8516-specific driver to provide muxing/GPIO/EINT metadata to the generic MediaTek pinctrl core.
- Risks: some labels look provisional or easy to mistranscribe, for example `SQICK /* WIP */` on `MSDC1_DAT3`. Many pads expose multiple audio/debug/storage roles, so mux mistakes can create hard-to-debug board bring-up failures. Dedicated high-speed pads near the end have very limited functions and should not be treated like generic GPIOs.
- Study notes: this SoC’s table is smaller than MT8365’s but still mixes standard GPIO naming with semantic pad names (`RTC32K_CK`, `WATCHDOG`, `PWRAP_*`, `MSDC*`). The debug monitor naming convention here uses bracketed suffixes like `DBG_MON_A[6]`.
