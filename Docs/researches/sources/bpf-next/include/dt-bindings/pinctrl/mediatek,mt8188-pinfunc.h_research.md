# Research: sources/bpf-next/include/dt-bindings/pinctrl/mediatek,mt8188-pinfunc.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mediatek,mt8188-pinfunc.h`
Purpose: generated pin/function mux table for MediaTek MT8188. Important symbols: thousands of `PINMUX_GPIO<n>__FUNC_<...>` macros that encode pin number plus mux function via `MTK_PIN_NO()` from `mt65xx.h`; suffixes like `I0`, `I1`, `O`, `B0`, `B1` are part of the generated naming scheme. Dependencies/integration: included by MT8188 DTS files to describe concrete pinmux states. Risks/study notes: this is large data, not logic; correctness hinges on exact token names and packed values, and the header guard terminator comment uses `__MEDIATEK_MT8188-PINFUNC_H`, which differs stylistically from the macro name but not functionally.
