# Research: sources/bpf-next/include/dt-bindings/pinctrl/am33xx.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/am33xx.h`
Purpose: AM33xx-specific pinctrl constants layered on top of OMAP pinctrl bindings. Important symbols: it includes `dt-bindings/pinctrl/omap.h`, undefines inherited macros, then redefines AM33xx-specific pull/input/slew flags, convenience `PIN_*` states, and a full pad-offset table from `AM335X_PIN_GPMC_AD0` through `AM335X_PIN_USB1_DRVVBUS`. Dependencies/integration: intended for DTS pinmux entries on AM335x-class SoCs. Risks/study notes: this header deliberately overrides generic OMAP macros, so include order matters; the offset constants are hardware register offsets, not GPIO numbers.
