# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt6797-pinfunc.h

Source group: `group-003734-3516dddcee52`
Grouped report: `Docs/researches/groups/group-003734-3516dddcee52_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt6797-pinfunc.h`
- Purpose: MT6797-specific pinmux binding map. It provides symbolic mux values for a much larger pad set than MT6795, spanning GPIO0 through GPIO261 in the visible file.
- Important symbols/configuration: macros use the form `MT6797_GPIO<N>__FUNC_<NAME>`. The table covers camera CSI pads, multiple SPI buses, DPI/DSI, I2S/TDM/PCM, UARTs, keypad, MSDC, SIM/UIM, RF/BPI/MIPI analog pins, JTAG/debug fabrics, modem/C2K interfaces, and board-control signals like `WATCHDOG`, `SYSRSTB`, `RTC32K_CK`.
- Dependencies: again depends on `<dt-bindings/pinctrl/mt65xx.h>` for `MTK_PIN_NO()`. No logic exists here beyond integer composition; correctness depends on the numeric mux values matching the silicon/pinctrl driver database.
- Integration role: consumed by DTS files for Helio X20/X25-class boards to describe pinctrl groups in a stable, source-level form. The header also exposes how many internal subsystems compete for pads: AP, modem, C2K, SCP, ANC, DFD, connectivity MCU, and debug monitors.
- Risks: this file has explicit commented-out alternative defines on GPIO72/73 and GPIO248/249, with replacement macros using different mux slots. That is a strong sign of prior numbering ambiguity; downstream users copying stale values from old docs or forks can get silent misconfiguration. The heavy presence of debug/JTAG aliases also increases accidental collision risk with production peripherals.
- Study notes: naming is more systematic than MT6795, and the mux space often reaches selector `7`, reflecting denser reuse. Pins near the start are CSI-only, middle ranges are mixed digital peripherals, and later ranges include many RF/MIPI/analog transport pads that are likely board-critical and less freely repurposed.
