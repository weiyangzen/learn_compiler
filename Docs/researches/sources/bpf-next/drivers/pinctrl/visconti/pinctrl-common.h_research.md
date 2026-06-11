# Research: sources/bpf-next/drivers/pinctrl/visconti/pinctrl-common.h

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/visconti/pinctrl-common.h`
Purpose: Shared Visconti description header for SoC data files and the common implementation.

Important symbols/configuration: Defines macros for pin arrays (`VISCONTI_PINS`), pin descriptors (`VISCONTI_PIN`), group-name arrays (`VISCONTI_GROUPS`), group descriptors (`VISCONTI_PIN_GROUP`), and function descriptors (`VISCONTI_PIN_FUNCTION`). Core structs are `visconti_desc_pin`, `visconti_mux`, `visconti_pin_group`, `visconti_pin_function`, and `visconti_pinctrl_devdata`.

Dependencies/integration: Acts as the contract between declarative SoC files and `visconti_pinctrl_probe()`.

Risks/study notes: Group names are suffixed with `"_grp"` by macro, so function group-name arrays must use those exact strings. `gpio_mux` is a per-pin array rather than a per-group mapping, matching the common GPIO enable path.
