# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt8186-pinfunc.h

Source group: `group-003735-88814c520f43`
Grouped report: `Docs/researches/groups/group-003735-88814c520f43_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt8186-pinfunc.h`
- **Purpose:** MT8186 pinmux binding header, enumerating encoded mux constants for `GPIO0` through `GPIO184`.
- **Important symbols/configuration:** The same `PINMUX_GPIO<n>__FUNC_<name>` pattern is used, with `MTK_PIN_NO(n) | alt` producing the DT-visible value. The visible mux space emphasizes `I2S0/1/2/3`, `SPI0..5`, `MSDC0/1`, `SPINOR`, `DPI_*`, `UART`, `PWM0..2`, `JTAG` for multiple subsystems, `SCP_SCL/SDA*`, `PWRAP_SPI0_*`, `SPMI_*`, and many `DBG_MON_*` pins.
- **Dependencies:** Includes local `"mt65xx.h"` rather than the angled include used by `mt8183-pinfunc.h`. The SPDX tag is also different: `(GPL-2.0-only OR BSD-2-Clause)`.
- **Integration role:** Supplies the symbolic pin-function values consumed by MT8186 DTS files and kernel pinctrl bindings. Because these macros compile into DT blobs, value changes are ABI-sensitive even though the header itself is declarative.
- **Risks:** Manual data maintenance is the main hazard. Several pins expose overlapping debug/JTAG/UART/storage roles, so a mistaken alt index would redirect a live board signal. The file also mixes product signals (`GPS_L1_ELNA_EN`, `PGD_*`, `GDU_*`, `LVTS_*`) with mainstream muxing, so reviewers need board-context when touching it.
- **Study notes:** Compared with MT8183, this map is more display- and test-heavy: many `DPI_DATA*` pins, explicit `SPINOR` routing, and multiple power/debug bring-up nets. Pins `84`-`88` and `119`-`123` are especially important because they bundle several JTAG/UDI/DFD paths.
