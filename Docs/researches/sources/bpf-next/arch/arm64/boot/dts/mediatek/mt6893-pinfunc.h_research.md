# Research: sources/bpf-next/arch/arm64/boot/dts/mediatek/mt6893-pinfunc.h

Source group: `group-000724-8aceed174550`
Grouped report: `Docs/researches/groups/group-000724-8aceed174550_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt6893-pinfunc.h`
- Purpose: MT6893 pinmux macro catalog for DTS use, same encoding style as other MediaTek SoC pinfunc headers: one symbolic macro per pad/function combination.
- Important symbols/configuration: `PINMUX_GPIO<n>__FUNC_<name>` spans GPIO0-GPIO219. The table exposes many mux domains: multiple SPI controller variants (`SPIx_A/B/C`), I2S/TDM/PCM audio paths, display/DSI/DP/LCM pins, BPI/ANT RF controls, SCP/SSPM/VPU/IPU/APU/MCUPM/CCU/ADSP JTAG signals, MSDC/UFS connectivity, AUXIF, and connectivity MCU debug/AICE routes.
- Dependencies: Includes `"mt65xx.h"` for `MTK_PIN_NO`. The file is declarative only; it exists to feed device-tree pinctrl bindings.
- Integration role: Board DTS files use these constants to define pin states for drivers. The naming also documents pad-sharing between modem, connectivity, display, storage, audio, and debug blocks.
- Risks: High mux density means many pads have security/debug alternatives as well as functional ones; mis-selection can disable peripherals or expose debug routes. Parameter-free macro encoding hides no validation, so invalid board combinations are only caught indirectly at runtime. Visible minor inconsistency: the closing comment says `__MT6893-PINFUNC_H` while the guard is `__MT6893_PINFUNC_H`; harmless, but a sign this is generated/edited text rather than hand-curated.
- Study notes: Compared with MT6878, this file emphasizes more multimedia/debug permutations and more explicit controller-instance suffixes. Follow pads by subsystem clusters: early pins are general peripheral/audio, middle pins cover BPI/MIPI/UART/debug, later pins cover connectivity, MSDC, power, and audio serial buses.
