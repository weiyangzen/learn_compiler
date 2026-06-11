# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt8365-pinfunc.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt8365-pinfunc.h`
Purpose: generated-style DT binding constants for MediaTek MT8365 pin multiplexing. Each macro encodes one pin number plus one alternate-function selector for use in device tree pinctrl states.

Important symbols/configuration: `MT8365_PIN_<n>_<name>__FUNC_<func>` expands to `(MTK_PIN_NO(n) | mux)`, so the low bits carry mux mode and `MTK_PIN_NO()` supplies the pin identity. The file covers pins `0..144` and exposes many subsystem mappings: DPI/DSI/LCM display pins, I2S/PCM/TDM audio, SPI/I2C/UART, MSDC/eMMC/SD, JTAG/debug, Wi-Fi/BT/connectivity, and assorted test/monitor routes like `DBG_MON_A*`/`DBG_MON_B*`.

Dependencies/integration role: depends on `<dt-bindings/pinctrl/mt65xx.h>` for `MTK_PIN_NO()`. This is a pure interface header consumed by DTS/DTSI files and MediaTek pinctrl drivers; it defines the stable token vocabulary that board descriptions use.

Risks: very large flat macro tables are hard to audit; collisions or swapped function names are difficult to spot manually. Multiple pins expose debug/test/JTAG paths, so board DTS mistakes can silently steal pins from functional peripherals. Some pins intentionally offer mirrored IO roles (`SPI_MI`/`SPI_MO`, UART RX/TX swaps), which increases configuration ambiguity.

Study notes: read it as a mux catalog, not executable logic. Grouping by pin ranges helps: early pins focus on display/audio/ext interfaces, midrange covers keypad/SPI/JTAG/UART/audio/I2C/camera, later ranges cover storage, PCM/I2S/DMIC/TDM, then connectivity control pins.
