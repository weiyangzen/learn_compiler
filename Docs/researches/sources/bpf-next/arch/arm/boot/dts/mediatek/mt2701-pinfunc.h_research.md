# Research: sources/bpf-next/arch/arm/boot/dts/mediatek/mt2701-pinfunc.h

Source group: `group-000685-41fc2b8f2ad2`
Grouped report: `Docs/researches/groups/group-000685-41fc2b8f2ad2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/mediatek/mt2701-pinfunc.h`
- Purpose: declarative pinmux binding header for the MediaTek MT2701 DTS layer; each macro encodes a physical pin number plus an alternate-function selector for use in device tree pinctrl nodes.
- Important symbols: `MT2701_PIN_*__FUNC_*` macros dominate the file; encoding depends on `MTK_PIN_NO()` from `dt-bindings/pinctrl/mt65xx.h`, with the low bits carrying the mux function index.
- Dependencies: relies on the shared MediaTek dt-binding helper header and on consumers in DTS/DTSI files that reference these symbolic pin/function names.
- Integration role: this is ABI-like data for board descriptions, covering many peripheral muxes visible here: PWRAP, SPI0/1/2, UARTs, I2S/PCM, MSDC, PCIe sideband pins, HDMI, Ethernet, JTAG, PWM, I2C, and debug monitor routes.
- Risks: visible data-quality hazards include `MT2701_PIN_79_URXD0__FUNC_` with an empty function suffix, inconsistent `GPIO` vs `GPI` naming on pins 91-100, and many high mux values (`10`, `11`, `14`) that make manual auditing error-prone. Because this is a flat macro table, mistakes silently propagate into DTS builds.
- Study notes: treat it as a generated pin catalog; for any board-level analysis, group pins by subsystem and watch for reversible signal pairs (`MI`/`MO`, `URXD`/`UTXD`) and multiple pins exposing the same PCIe or debug functions.
