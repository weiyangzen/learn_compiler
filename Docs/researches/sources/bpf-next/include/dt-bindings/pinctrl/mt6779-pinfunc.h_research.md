# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt6779-pinfunc.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt6779-pinfunc.h`
Purpose: generated pin/function mux table for MediaTek MT6779. Important symbols: `PINMUX_GPIO<n>__FUNC_<name>` macros, all packed using `MTK_PIN_NO()` from `mt65xx.h`. Dependencies/integration: used directly in MT6779 DTS pinctrl nodes. Risks/study notes: like the MT8188 header, it is effectively generated ABI data; token names are long and dense, so copy/paste or manual edits are high-risk.
