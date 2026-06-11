# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt65xx.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt65xx.h`
Purpose: common MediaTek pinctrl packing helpers and pull/drive constants. Important symbols: `MTK_PIN_NO`, `MTK_GET_PIN_NO`, `MTK_GET_PIN_FUNC`, pull-up/down resistor selection encodings, and standardized drive-strength values in mA. Dependencies/integration: base dependency for generated MediaTek pinmux headers like MT8188 and MT6779. Risks/study notes: the packed format uses the upper bits for pin number and low nibble for function, so function values above 15 would not fit this scheme.
