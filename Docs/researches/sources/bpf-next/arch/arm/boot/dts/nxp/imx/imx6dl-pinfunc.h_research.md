# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6dl-pinfunc.h

Source group: `group-000687-3950e59320e8`
Grouped report: `Docs/researches/groups/group-000687-3950e59320e8_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6dl-pinfunc.h`

Purpose: SoC pin-mux definition header for i.MX6 DualLite in the ARM device-tree source tree. It exports pad/function macros consumed by DTS pinctrl nodes, where each macro expands to the documented 5-tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.

Important symbols/configuration: The file is almost entirely `#define MX6QDL_PAD_*__*` entries covering CSI, DI/DISP, EIM, ENET, GPIO, KEY, NAND, RGMII, and SD pads. Names encode both the physical pad and the selected alternate function, which is the main lookup surface for board DTS authors. Many pads expose multiple daisy-chain options through different `input_val` settings, especially UART/I2C/ECSPI routes. The include guard is `__DTS_IMX6DL_PINFUNC_H`.

Dependencies: This header depends on Linux DTS pinctrl bindings and the i.MX pinctrl driver understanding the five-cell tuple format. It has no C logic or local helper macros; all semantics are in the literal constants and the naming convention.

Integration role: Board `.dts`/`.dtsi` files include or reference these macros to declare pin groups without hard-coding raw register offsets. It is effectively an ABI-like source artifact between human-authored DTS data and the SoC pinctrl driver.

Risks: Errors here are high-impact and quiet: a wrong tuple can route the wrong peripheral, select the wrong input daisy, or break boot media/debug UART with no compile-time detection. The file mixes many overlapping alternatives on the same pad, so copy/paste misuse in DTS is easy. One visible anomaly is `MX6QDL_PAD_GPIO_6__ENET_IRQ` using `0x03c 0x11 0xff000609`, which does not match the normal tuple shape and is worth verifying against the generator/source data before relying on it.

Study notes: The `MX6QDL_` prefix is shared with some i.MX6QDL naming conventions even though this file is DualLite-specific; the actual tuple values are what distinguish the silicon. Good anchors for understanding usage are pads with both TX/RX or RTS/CTS variants, because they show how `input_reg` and `input_val` select daisy inputs. Treat this as declarative hardware mapping, not as code with behavior.
