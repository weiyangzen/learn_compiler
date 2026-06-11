# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8196.h

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8196.h`
- Purpose: MT8196 SoC pin description plus explicit external-interrupt routing metadata. Compared with MT8195, this file carries both mux tables and a dedicated `eint_pins` table.
- Important symbols: `EINT_INVALID_BASE`, `mtk_pins_mt8196[]`, `eint_pins_mt8196[]`, `NO_EINT_SUPPORT`, `MTK_EINT_PIN`. The tail `veint271` to `veint292` entries are virtual EINT-only pins with `NULL` mux names.
- Dependencies: uses `pinctrl-paris.h` macros/types; depends on Paris/common EINT code understanding both `MTK_EINT_FUNCTION(...)` in the pin descriptors and the separate `struct mtk_eint_pin` routing table.
- Integration role: intended for a newer SoC-specific driver that needs explicit `(instance, index, debounce)` EINT routing instead of only the simpler inline `eint_n` field.
- Risks: there are two interrupt representations to keep in sync. Pins with `NO_EINT_SUPPORT` in `mtk_pins_mt8196[]` must also stay aligned with `EINT_INVALID_BASE` entries in `eint_pins_mt8196[]`. The virtual EINT entries are not normal GPIOs, so misuse as regular pins would be a likely bug source.
- Study notes: this SoC has a much larger namespace than earlier MTK parts here, up to pin `292`, and mixes real GPIO banks with virtual interrupt-only entries. Several pins also encode VLP/VCORE domain routing, suggesting more cross-domain mux complexity than the older tables.
