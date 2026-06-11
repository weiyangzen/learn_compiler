# Research: sources/bpf-next/arch/arm64/boot/dts/mediatek/mt2712-pinfunc.h

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt2712-pinfunc.h`
- Purpose: MediaTek MT2712 pin function binding header that maps each pin and alternate function into the encoded form expected by MTK pinctrl consumers.
- Important symbols/configuration: every macro uses `MTK_PIN_NO(n) | func` and depends on `<dt-bindings/pinctrl/mt65xx.h>` for `MTK_PIN_NO`; the visible table covers EINT, PWM, USB VBUS/IDDIG, keypad, camera clocks, NAND/MSDC/NOR, GBE, UART, SPI, I2S/TDM/PCM/MRG, JTAG/DFD/UDI, PCIe, watchdog, and many debug monitor alternatives.
- Dependencies/integration role: DTS pinctrl states use these macros as compact encodings rather than raw register tuples; the actual bit layout is abstracted by the shared MediaTek pinctrl binding helper macro.
- Risks/study notes: unlike the NXP pinfunc headers, this file encodes only pin number plus function selector, so electrical settings live elsewhere; many pins intentionally alias TX/RX or multiple audio buses, making function choice semantically tricky; debug/DFD/UDI alternatives suggest some modes are manufacturing or bring-up oriented rather than normal runtime use.
