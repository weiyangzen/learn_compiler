# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt2701.h

Source group: `group-003006-50b91773e2a9`
Grouped report: `Docs/researches/groups/group-003006-50b91773e2a9_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt2701.h`
Purpose: SoC pin database for MT2701 in the older framework. It enumerates pins 0 through 279, each with name, EINT mapping, and multiplexed function list.

Important symbols/configuration: `mtk_pins_mt2701[]` is the single substantive symbol. Each entry uses `MTK_PIN(PINCTRL_PIN(...), ..., MTK_EINT_FUNCTION(...), MTK_FUNCTION(...))`. Function lists expose mux value to string-name mappings, often with alternates for peripheral functions, debug monitors, and board-specific aliases. Some pins deliberately use `NO_EINT_SUPPORT`; some mux values appear duplicated under different names for platform variants, such as PCIe reset lines.

Dependencies: Includes `pinctrl-mtk-common.h` and kernel `pinctrl.h`; intended to be consumed by an MT2701 SoC driver not shown here.

Integration role: This is descriptor data only. The older common driver uses it to build group names, validate mux values, resolve GPIO mode, and translate EINT numbers.

Risks: The table is large and semantically dense. Duplicate muxvals with different labels and variant-specific comments mean consumers must treat names as descriptive, not unique identifiers. Because the common driver validates by pin-local function list, any missing `GPIOx` or EINT mux entry would directly break GPIO/EINT enable flows.

Study notes: This file is a reference map, not executable logic. Useful fields to track are pin number, `eintmux/eintnum`, and whether function 0 is a GPIO-capable mode with the expected `GPIO` prefix used by the old common driver’s GPIO-mode lookup.
