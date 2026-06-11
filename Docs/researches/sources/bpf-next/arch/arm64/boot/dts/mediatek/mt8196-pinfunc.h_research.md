# Research: sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8196-pinfunc.h

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8196-pinfunc.h`
Purpose: MediaTek MT8196 DT binding header that enumerates pinmux selector values for GPIO0..GPIO270. Each macro encodes `MTK_PIN_NO(pin) | function` so DTS files can name alternate functions symbolically instead of hard-coding mux integers.

Important symbols/configuration: `PINMUX_GPIOx__FUNC_*` covers GPIO mode plus many peripheral modes: SPI/I2S/DMIC/UART/DP/DSI/PCIe/JTAG/clock/debug/GbE/touch-panel routes. Dependency is `dt-bindings/pinctrl/mt65xx.h`, which supplies `MTK_PIN_NO()`. Integration role is purely ABI-like: DTS pinctrl nodes include these constants, and pin controller drivers interpret the packed values.

Risks/study notes: this is mechanically generated-looking data, so maintenance risk is wrong mux numbers, duplicated semantic routes, or stale naming rather than algorithmic bugs. Notable edge case: some pins list multiple unrelated subsystems on the same function slot, so downstream DTS authors must cross-check SoC package/board wiring carefully. Good study path is grouping pins by peripheral family rather than reading linearly.
