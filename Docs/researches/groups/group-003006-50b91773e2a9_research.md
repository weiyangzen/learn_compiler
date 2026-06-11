## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8196.c`
Purpose: MT8196 SoC pinctrl driver using the newer `pinctrl-paris` / common-v2 style. The file is almost entirely SoC data tables describing how 271 pins map onto register fields for mode, direction, input/output, Schmitt trigger, input enable, pull control, drive strength, advanced drive, and resistance selection, then exposes that data through a `platform_driver`.

Important symbols/configuration: `PIN_FIELD_BASE`/`PINS_FIELD_BASE` wrap `PIN_FIELD_CALC`; the major tables are `mt8196_pin_*_range[]`, collected into `mt8196_reg_cals[PINCTRL_PIN_REG_MAX]`. `mt8196_pull_type[]` is critical because it selects per-pin bias semantics among plain PU/PD, PUPD+R0/R1, and PU/PD+RSEL variants. `mt8196_pin_rsel_val_range[]` maps RSEL indices to explicit pull-up/pull-down resistances. `mt8196_data` wires everything together, notably `base_names`, `eint_hw`, `pin_rsel`, `bias_set_combo/get_combo`, `drive_set/get_rev1`, and raw advanced-drive ops.

Dependencies: Includes `pinctrl-mtk-mt8196.h` for pin descriptors / EINT pin data and `pinctrl-paris.h` plus the common-v2 infrastructure for register lookup and config callbacks. Probe path depends on `mtk_paris_pinctrl_probe` and PM hooks `mtk_paris_pinctrl_pm_ops`.

Integration role: This is the MT8196 SoC-specific backend consumed by the generic MediaTek pinctrl core. Device tree matches `mediatek,mt8196-pinctrl`; runtime behavior is driven by the register-field tables rather than custom logic.

Risks: The file is data-heavy and error-prone. Duplicate or unexpected mappings are visible in places, for example repeated SMT entries over multiple pins sharing identical bits and mixed fixed/non-fixed field semantics; any bad pin/base/bit tuple silently misprograms hardware. `mt8196_pull_type[]` must stay consistent with the presence of corresponding `PUPD/R0/R1/PU/PD/RSEL` tables or combo bias operations will fail or misreport state.

Study notes: Read this alongside the common-v2 lookup path: `mtk_hw_pin_field_lookup()`, `mtk_pinconf_bias_set_combo()`, and `mtk_pinconf_drive_set_rev1()`. The most important mental model is that this file does not implement policy; it declares register topology for the generic helpers.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8365.c`
Purpose: MT8365 pinctrl driver built on the older `pinctrl-mtk-common` framework. It defines per-pin drive groups, special pull-up/down programming rules, and irregular IES/SMT mappings, then hands those to the shared probe path.

Important symbols/configuration: `mt8365_drv_grp[]` defines three drive-strength encoding classes. `mt8365_pin_drv[]` maps each pin to a drive register offset, bit position, and group class. `mt8365_spec_pupd[]` lists pins whose PUPD/R0/R1 bits live in the same register and therefore need special handling through `mtk_pctrl_spec_pull_set_samereg`. `mt8365_ies_set[]` and `mt8365_smt_set[]` define nonuniform input-enable / Schmitt mappings. `mt8365_set_clr_mode()` is notable: unlike the generic set/clear write-only flow, it updates full R/W registers for pullen/pullsel on this SoC.

Dependencies: Uses `pinctrl-mtk-common.h`, `pinctrl-mtk-mt8365.h`, `regmap`, DT bindings `mt65xx.h`, and common helpers `mtk_pctrl_common_probe`, `mtk_pctrl_spec_pull_set_samereg`, `mtk_pconf_spec_set_ies_smt_range`. PM uses `mtk_eint_pm_ops`.

Integration role: `mt8365_pinctrl_data` is the SoC descriptor matched by `mediatek,mt8365-pinctrl`. The generic common driver consumes its offsets, special handlers, and EINT layout to expose pinmux/GPIO/pinconf.

Risks: Correctness depends on the large handcrafted tables. `mt8365_set_clr_mode()` changes the usual register access contract and is easy to overlook when debugging pull state. `type1_start = 145` and `type1_end = 145` means the secondary regmap routing window is effectively empty under the `< end` comparison in common code; if intentional it disables type1 selection, if not it is a fencepost hazard.

Study notes: Focus on how the old common layer dispatches to SoC hooks: `spec_pull_set`, `spec_ies_smt_set`, and `mt8365_set_clr_mode`. This file is a good example of the old framework compensating for irregular register layouts with callback hooks instead of per-field tables.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8516.c`
Purpose: MT8516 SoC pinctrl driver for the older common framework. Like MT8365, it is mostly a declarative hardware map: drive-strength groups, special pull configuration pins, and special IES/SMT bit locations.

Important symbols/configuration: `mt8516_drv_grp[]` defines the supported drive encodings. `mt8516_pin_drv[]` assigns drive register offsets and group classes to pins. `mt8516_spec_pupd[]` enumerates pins whose pull-up/down configuration must be programmed via shared-register `PUPD/R1/R0` fields. `mt8516_ies_set[]` and `mt8516_smt_set[]` map pins/ranges onto nonuniform input-enable and Schmitt control bits. `mt8516_pinctrl_data` sets base offsets for direction, pull enable/select, data in/out, pinmux, plus EINT geometry.

Dependencies: Depends on `pinctrl-mtk-common.h`, `pinctrl-mtk-mt8516.h`, DT bindings, `regmap`, and the generic probe `mtk_pctrl_common_probe`. PM again uses `mtk_eint_pm_ops`.

Integration role: Matched by `mediatek,mt8516-pinctrl`; the shared core turns this SoC metadata into pinmux, GPIO, debounce, and external interrupt support.

Risks: The drive table is sparse and non-monotonic in pin numbering, so omissions are easy to miss. `MODULE_DEVICE_TABLE(of, mt8516_pctrl_match)` is present here but not in every sibling driver, which matters for module autoload behavior. `type1_start = 125`, `type1_end = 125` has the same empty-range/fencepost caveat as MT8365 under the old common helper’s `< type1_end` check.

Study notes: Compare this file with MT8365 to see the stable old-framework shape: SoC files mostly differ in offset tables and special-pin exceptions, not control flow.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common-v2.c`
Purpose: Shared MediaTek pinctrl/pinconf library for the newer register-field-driven driver family. It abstracts per-pin register lookup, pin bias/drive programming, and EINT integration from SoC table data.

Important symbols/configuration: `struct mtk_drive_desc` and `mtk_drive[]` encode current ranges for drive groups. `mtk_hw_pin_field_lookup()` is the core interpreter of `mtk_pin_field_calc` tables; it binary-searches a field range, computes base/offset/bit position/mask, and handles fields that span register boundaries via `next`. `mtk_hw_set_value()` / `mtk_hw_get_value()` are the central accessors used by SoC drivers. Bias helpers are split across revision styles: plain `PU/PD`, `PULLEN/PULLSEL`, `PUPD/R0/R1`, and `PU/PD+RSEL`, with `mtk_pinconf_bias_set_combo()` / `get_combo()` selecting per-pin behavior via `pull_type`. Advanced helpers include raw drive access and `adv_pull` / `adv_drive` programming. `mtk_build_eint()` maps extra EINT register bases from DT `reg-names` and wires `mtk_eint_do_init()`.

Dependencies: Uses `mtk-eint.h`, `pinctrl-mtk-common-v2.h`, MMIO accessors, OF APIs, and shared debounce tables referenced by SoC descriptors. Exported functions are intended for SoC-specific drivers and potentially other MediaTek pinctrl modules.

Integration role: This is the execution engine behind data-driven newer SoCs such as MT8196. SoC files provide field tables and callbacks; this file provides the logic that interprets them.

Risks: `mtk_hw_pin_field_lookup()` assumes each field range array is sorted by pin range because it uses binary search; unsorted SoC tables will fail subtly. `pfd->mask = (1 << c->x_bits) - 1` is unsafe if `x_bits` ever reached 32, though visible callers stay below that. Several helpers degrade from one pull model to another; mismatched `pull_type` and actual register support can produce confusing `-ENOTSUPP` or fallback behavior.

Study notes: This file is the key to understanding newer MediaTek pinctrl drivers. Follow the path `SoC table -> field lookup -> hw_set/get -> bias/drive helper`. The virtual-GPIO EINT support is also important: pins can expose EINT numbers without a real GPIO function.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common-v2.h`
Purpose: Public interface and data-model header for the newer MediaTek pinctrl framework. It defines register-field macros, pin/range descriptors, pull-type flags, and the main `mtk_pin_soc` / `mtk_pinctrl` structures consumed by `pinctrl-mtk-common-v2.c` and SoC drivers.

Important symbols/configuration: `PIN_FIELD_CALC`, `PIN_FIELD`, `PINS_FIELD`, and `PIN_RSEL` are the table-construction macros used heavily by SoC files. `enum { PINCTRL_PIN_REG_* }` is the canonical field namespace shared across SoC tables and common helpers. `MTK_PULL_*` flags define the selectable bias models and combinations. `struct mtk_pin_field_calc` describes how pins map to register fields; `struct mtk_pin_rsel` adds resistance-selection metadata. `struct mtk_pin_soc` is the major integration contract, holding tables, EINT data, base-name metadata, pull typing, and function pointers for bias/drive operations.

Dependencies: Includes GPIO and EINT definitions and refers to kernel pinctrl core types like `group_desc` and `pinfunction`, which are not defined here. It is tightly coupled to the common-v2 implementation.

Integration role: Every common-v2 SoC driver populates `mtk_pin_soc` using the types/macros declared here; the common-v2 C file exports the runtime against this ABI-like contract.

Risks: The header carries a large amount of implicit protocol. For example, `pull_type[]` indices must align exactly with pin numbers, field arrays must be sortable, and `nbase_names` must match DT `reg-names` ordering assumptions in `mtk_build_eint()`. Misuse is not strongly type-checked.

Study notes: Treat this as the schema for newer MediaTek pinctrl drivers. Understanding `mtk_pin_field_calc`, `mtk_pin_reg_calc`, and `mtk_pin_soc` is more valuable than memorizing individual helper prototypes.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common.c`
Purpose: Older shared MediaTek pinctrl/GPIO/pinconf implementation. It handles DT pinmux parsing, pinctrl/pinmux ops, GPIO ops, pull and drive configuration, and EINT integration for SoCs that use `struct mtk_pinctrl_devdata` rather than per-field register calculators.

Important symbols/configuration: `mtk_get_regmap()` implements the dual-regmap selection based on `type1_start/type1_end`. `mtk_pmx_gpio_set_direction()`, `mtk_gpio_set()`, and `mtk_pmx_set_mode()` are the basic GPIO/pinmux register writers. `mtk_pconf_set_ies_smt()` and `mtk_pconf_spec_set_ies_smt_range()` handle both uniform and irregular input-enable / Schmitt layouts. `mtk_pctrl_spec_pull_set_samereg()` programs special `PUPD/R1/R0` pins. `mtk_pconf_set_pull_select()` is the main old-style bias helper, with MT8365-specific override support. `mtk_pctrl_dt_subnode_to_map()` parses DT `pinmux` properties into pinctrl maps. `mtk_pctrl_init()` builds the full controller instance, registers pinctrl and GPIO chips, then optionally initializes EINT.

Dependencies: Uses pinctrl core helpers, regmap/syscon, OF, GPIO core, and `mtk-eint`. Consumes `pinctrl-mtk-common.h` SoC descriptors and device-tree encodings from `dt-bindings/pinctrl/mt65xx.h`.

Integration role: This is the generic execution layer for older SoC drivers such as MT8365 and MT8516. Those files contribute static metadata and special callbacks; this file does the runtime work.

Risks: The code relies on many SoC-provided callback quirks, making control flow nonuniform. `mtk_pconf_parse_conf()` only supports a limited config subset. The dual-regmap routing uses `pin >= type1_start && pin < type1_end`, so equal start/end disables the alternate regmap. There are also some visible naming inconsistencies (`pctl->chip` used as both pointer and value-like handle in calls) that are easy to misread during maintenance.

Study notes: This file shows the pre-v2 design philosophy: more ad hoc callbacks, less explicit register-field metadata. Compare it with common-v2 to understand why newer drivers moved to declarative field tables.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common.h`
Purpose: Header for the older MediaTek pinctrl framework. It defines pin/function descriptors, drive-group metadata, special pull/IES/SMT tables, SoC device data, and exported helper interfaces used by older SoC drivers.

Important symbols/configuration: `MTK_PIN`, `MTK_EINT_FUNCTION`, and `MTK_FUNCTION` build `mtk_desc_pin` tables. `SET_ADDR` / `CLR_ADDR` encode the set/clear register stride logic. `struct mtk_drv_group_desc`, `struct mtk_pin_drv_grp`, `struct mtk_pin_spec_pupd_set_samereg`, and `struct mtk_pin_ies_smt_set` define the old framework’s main metadata tables. `struct mtk_pinctrl_devdata` is the core SoC contract, including offsets, group tables, special callbacks, EINT layout, and pinmux geometry.

Dependencies: Pulls in regmap, generic pinconf, pinctrl core, and `mtk-eint.h`. It is the companion schema to `pinctrl-mtk-common.c`.

Integration role: Older SoC drivers populate `mtk_pinctrl_devdata` and pin descriptor arrays declared against this header, then hand them to `mtk_pctrl_common_probe()`.

Risks: Many semantics are convention-based. Callback contracts such as `spec_pull_set()` returning zero on success/nonzero on fallback are easy to misuse. `NO_EINT_SUPPORT` is an 8-bit `255` here, unlike the v2 header’s `U16_MAX`, so mixing descriptor styles would be incorrect.

Study notes: This header and `pinctrl-mtk-common-v2.h` represent two distinct MediaTek driver generations. The old header is centered on per-SoC callback hooks and coarse register offsets rather than generalized field calculation.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt2701.h`
Purpose: SoC pin database for MT2701 in the older framework. It enumerates pins 0 through 279, each with name, EINT mapping, and multiplexed function list.

Important symbols/configuration: `mtk_pins_mt2701[]` is the single substantive symbol. Each entry uses `MTK_PIN(PINCTRL_PIN(...), ..., MTK_EINT_FUNCTION(...), MTK_FUNCTION(...))`. Function lists expose mux value to string-name mappings, often with alternates for peripheral functions, debug monitors, and board-specific aliases. Some pins deliberately use `NO_EINT_SUPPORT`; some mux values appear duplicated under different names for platform variants, such as PCIe reset lines.

Dependencies: Includes `pinctrl-mtk-common.h` and kernel `pinctrl.h`; intended to be consumed by an MT2701 SoC driver not shown here.

Integration role: This is descriptor data only. The older common driver uses it to build group names, validate mux values, resolve GPIO mode, and translate EINT numbers.

Risks: The table is large and semantically dense. Duplicate muxvals with different labels and variant-specific comments mean consumers must treat names as descriptive, not unique identifiers. Because the common driver validates by pin-local function list, any missing `GPIOx` or EINT mux entry would directly break GPIO/EINT enable flows.

Study notes: This file is a reference map, not executable logic. Useful fields to track are pin number, `eintmux/eintnum`, and whether function 0 is a GPIO-capable mode with the expected `GPIO` prefix used by the old common driver’s GPIO-mode lookup.
