# Research: sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8516-pinfunc.h

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8516-pinfunc.h`
Purpose: MT8516 pinmux binding header for DTS, same role as MT8196 but older naming style: `MT8516_PIN_<n>_<signal>__FUNC_<alt>`. It maps board-visible pin names and external interrupt aliases to mux values.

Important symbols/configuration: each define is still `MTK_PIN_NO(n) | mode`; dependency is again `dt-bindings/pinctrl/mt65xx.h`. The file exposes multifunction reuse across UART/I2S/TDM/PWM/SPI/MMC/NAND/camera/test/JTAG/antenna-selection and includes many display/camera differential input pads with only GPIO/basic-function choices.

Risks/study notes: naming preserves original pad purpose (`EINTx`, `MSDCx`, `JTMS`, etc.), which is useful for board bring-up but can obscure that many alternates are mutually exclusive across subsystems. Some pads are `GPIxx` not `GPIOxx`, indicating input-only style naming in the binding; DTS authors must not assume full GPIO capabilities from the macro name alone. Best read alongside the pinctrl driver/schema that consumes these encoded modes.
