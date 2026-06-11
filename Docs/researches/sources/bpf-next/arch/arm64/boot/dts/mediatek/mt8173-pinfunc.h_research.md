# Research: sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8173-pinfunc.h

Source group: `group-000724-8aceed174550`
Grouped report: `Docs/researches/groups/group-000724-8aceed174550_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8173-pinfunc.h`
- Purpose: MT8173 device-tree pinmux definitions, using the same older naming convention as MT8167: `MT8173_PIN_<n>_<pad>__FUNC_<alt>`.
- Important symbols/configuration: Covers pins for IRDA, I2S/PCM/MRG audio, DSI/display PWM, USB VBUS/IDDIG, camera sensor interface signals, multiple MSDC banks, SPI, UARTs, keypad matrix, HDMI/CEC/HDCP, PWRAP, watchdog/RTC, SRCLKENA lines, and JTAG/DFD/AP_MD32 debug paths.
- Dependencies: Includes `<dt-bindings/pinctrl/mt65xx.h>` and relies on `MTK_PIN_NO` for encoding. The header itself is static macro data.
- Integration role: Used by ARM64 DTS files to select mux functions for MT8173 boards. The macro names preserve subsystem context, which helps when matching DTS settings to hardware documentation.
- Risks: Several names contain sanitized suffixes like `_1`, `_2`, or trailing underscores (`SPI_CK_3_`, `DBG_MON_A_20_`), so string-based consumers should not expect pretty canonical names. Many pins have mirrored RX/TX or MI/MO swap options; choosing the wrong direction still yields a valid constant. Since this is effectively binding surface, downstream DTS compatibility depends on macro stability.
- Study notes: The file reflects an older SoC generation with fewer pads than MT6878/MT6893 but still substantial mux overlap. Useful reading strategy is to track subsystem blocks: pins 22-28/57-78 are heavy on MSDC, 83-95 on audio/clocking, and 108-112 on JTAG/DFD.
