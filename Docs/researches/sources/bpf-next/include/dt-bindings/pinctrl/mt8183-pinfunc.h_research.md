# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt8183-pinfunc.h

Source group: `group-003735-88814c520f43`
Grouped report: `Docs/researches/groups/group-003735-88814c520f43_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt8183-pinfunc.h`
- **Purpose:** Device-tree binding header for MediaTek MT8183 pin multiplexing, defining numeric constants for `GPIO0` through `GPIO179`.
- **Important symbols/configuration:** Every macro follows `PINMUX_GPIO<n>__FUNC_<name> (MTK_PIN_NO(n) | alt)` where `alt` is the mux selector. `FUNC_GPIO<n>` is always mode `0`; higher values map that pin to peripherals such as `I2S*`, `SPI*`, `MSDC*`, `PCM*`, `UART`, `JTAG`, `BPI`, `MIPI*`, `UFS_*`, `PWRAP_SPI0_*`, `SRCLKENA*`, `WATCHDOG`, and many debug monitor lines.
- **Dependencies:** Depends on `<dt-bindings/pinctrl/mt65xx.h>` for `MTK_PIN_NO()`. This file contributes constants only; there is no executable logic.
- **Integration role:** These macros are the stable compile-time interface used by DTS/DTSI pinctrl nodes and matched by the MT8183 pinctrl driver’s mux tables. The encoded integer values are effectively part of DT ABI.
- **Risks:** The file is entirely hand-maintained macro data, so renumbering pins, changing alt-function integers, or copy/paste mistakes would silently alter DT behavior. Sparse mux slots are common and should not be “normalized.” The closing `#endif` comment uses `__MT8183-PINFUNC_H`, which is only a comment typo.
- **Study notes:** MT8183 exposes a broad mixed-use pin map: audio paths dominate early pins, storage and debug/JTAG are dense in the middle, and RF/BPI/MIPI/UFS/audiobus control appears later. Repeated names like `IDDIG`, `USB_DRVVBUS`, `SRCLKENAI*`, and `DVFSRC_EXT_REQ` indicate multiple routing options for the same logical signal.
