# Research: sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8167-pinfunc.h

Source group: `group-000724-8aceed174550`
Grouped report: `Docs/researches/groups/group-000724-8aceed174550_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8167-pinfunc.h`
- Purpose: Older-style DT pin function header for MT8167. It maps pins to mux values, but names include the pad’s canonical signal name and EINT index, e.g. `MT8167_PIN_0_EINT0__FUNC_GPIO0`.
- Important symbols/configuration: Macros cover GPIO/EINT pins, PWRAP, RTC/watchdog, UART, MRG/I2S/TDM/PCM audio, DPI/DSI/HDMI, camera sensor pins, MSDC, NAND-style alternate signals, debug/JTAG/UDI/DFD routes, and many test/debug monitor outputs.
- Dependencies: Includes `<dt-bindings/pinctrl/mt65xx.h>` instead of a local header, which makes its dependency more clearly part of the DT binding layer.
- Integration role: Intended for DTS consumers that need stable symbolic mux constants. The longer macro names preserve original pad naming, useful when correlating with datasheets and pinout tables.
- Risks: Naming is less uniform than newer headers. Some pads are declared as `__FUNC_GPIxx` rather than `GPIOxx` for differential/PHY-style pins, so tooling that assumes a `GPIO` prefix may fail. As with all such headers, alternate functions are mutually exclusive and there is no compile-time validation of board-level conflicts.
- Study notes: This file looks strongly generated from a pad database, including verbose per-pad naming and many legacy multimedia/storage aliases. It is useful to read per pin, not per peripheral, because single pads often bridge unrelated blocks such as debug, display, external Ethernet-style signals, and audio.
