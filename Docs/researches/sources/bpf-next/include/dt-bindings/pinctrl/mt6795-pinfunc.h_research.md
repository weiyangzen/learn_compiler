# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt6795-pinfunc.h

Source group: `group-003734-3516dddcee52`
Grouped report: `Docs/researches/groups/group-003734-3516dddcee52_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt6795-pinfunc.h`
- Purpose: device-tree binding constants for MT6795 pin multiplexing. Each macro encodes a pin number plus mux selector so DTS pinctrl states can name functions symbolically instead of using raw integers.
- Important symbols/configuration: `PINMUX_GPIO<N>__FUNC_<NAME>` expands to `(MTK_PIN_NO(N) | mux)`. `FUNC_GPIO<N>` is always mux `0`; alternate functions cover UART, I2S/PCM, MSDC, SPI, keypad, DPI/DSI, JTAG/DFD, RF/BPI/BSI, PWM, I2C, and modem-facing signals.
- Dependencies: only visible dependency is `<dt-bindings/pinctrl/mt65xx.h>`, which must provide `MTK_PIN_NO()`. That macro is the ABI boundary that turns these names into the encoded value consumed by the pinctrl driver and DTS compiler output.
- Integration role: this header is a SoC-specific vocabulary layer for board `.dts/.dtsi` files. It matches MT6795 pinctrl driver expectations and keeps board files readable and less error-prone.
- Risks: the file is a large hand-maintained table, so wrong mux indices or copy/paste drift are plausible; many pins expose mutually exclusive debug/modem/audio mappings, so selecting a convenient alternate function can silently steal bring-up or factory-test paths. Naming is also inconsistent with newer headers here (`PINMUX_...` vs `MT6797_...` / `MT7623_PIN_...`), which matters for scripted consumers.
- Study notes: function clusters are easy to spot by pin ranges: low pins are audio/UART/JTAG-heavy, mid ranges cover storage and RF/BPI, high ranges add display, keypad, MSDC, SPI, power-wrap, audio, and clock/control pins. Repeated bidirectional definitions like `URXDx`/`UTXDx` on adjacent pins are common and worth checking carefully in DTS reviews.
