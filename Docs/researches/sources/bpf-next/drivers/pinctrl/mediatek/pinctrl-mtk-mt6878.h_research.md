# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6878.h

Source group: `group-003008-06f04fb89565`
Grouped report: `Docs/researches/groups/group-003008-06f04fb89565_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt6878.h`
- Purpose: SoC-specific pin database for MT6878 using the newer `pinctrl-paris.h` schema. It defines the full GPIO/mux catalog in `mtk_pins_mt6878[]` and a separate external-interrupt routing table in `eint_pins_mt6878[]`.
- Important symbols/configuration: `MTK_PIN`, `MTK_FUNCTION`, `MTK_EINT_FUNCTION`, `DRV_GRP4`, `NO_EINT_SUPPORT`, and `MTK_EINT_PIN`. Most pins are regular muxable GPIOs; pins `117-195` often mark `NO_EINT_SUPPORT`; pins `196-215` are placeholder GPIO descriptors with `MTK_FUNCTION(0, NULL)` but still receive EINT mappings.
- Dependencies: Relies on `pinctrl-paris.h` for descriptor types `struct mtk_pin_desc` and `struct mtk_eint_pin` plus the macro DSL. No register layout is present here; this is declarative data consumed elsewhere.
- Integration role: Feeds the MT6878 pinctrl driver with pin names, mux alternatives, drive group assignment, and explicit EINT-bank/index routing. The split EINT table suggests the backend needs separate interrupt-controller topology, not just per-pin EINT IDs.
- Risks: This file is almost entirely hand-maintained data, so off-by-one GPIO numbering, swapped mux names, bad EINT tuples, or stale debug/JTAG aliases are the main failure modes. The null-function tail entries are easy to mishandle if downstream code assumes every pin has a named GPIO function. Repeated signal names across many pins also raise collision/debug difficulty.
- Study notes: MT6878 is dense in debug, modem, SCP/SSPM, connectivity, camera, SD/eMMC, and audio routes. For interrupt analysis, compare `MTK_EINT_FUNCTION(...)` in the pin list with presence/absence in `eint_pins_mt6878[]`; they are not a simple one-entry-per-pin mirror.
