# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6q-pinfunc.h

Source group: `group-000687-3950e59320e8`
Grouped report: `Docs/researches/groups/group-000687-3950e59320e8_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6q-pinfunc.h`

Purpose: Equivalent pin-function map for i.MX6 Quad. It serves the same DTS-facing role as the DualLite header but with Quad-specific register offsets, mux options, and extra IP blocks such as `IPU2_*` and `ECSPI5_*`.

Important symbols/configuration: The file defines `MX6QDL_PAD_*__*` macros despite being in `imx6q-pinfunc.h`; the symbol namespace stays shared, but tuple contents are Quad-specific. Compared with the DualLite file, many entries target `IPU2_CSI1_*`, `IPU2_DISP0_*`, and `IPU2_SISG*`, reflecting the richer display/camera fabric on i.MX6Q. Several pads also expose ECSPI5 alternatives absent from the DualLite subset shown. Include guard is `__DTS_IMX6Q_PINFUNC_H`.

Dependencies: Same dependency model as the other pinfunc headers: DTS pinctrl nodes and the i.MX pinctrl binding/driver interpret the exported five-cell tuples. There is no executable code; the dependency is on stable naming and tuple layout.

Integration role: This header is the source-of-truth mapping used by Quad-family board descriptions when defining pin groups. It separates board intent from raw register numbers and lets DTS express peripheral routing symbolically.

Risks: Cross-SoC confusion is the main maintenance risk because the macro names look very similar to `imx6dl-pinfunc.h`, but the register offsets and some alternate functions differ materially. Accidentally mixing Quad and DualLite headers/macros in board work would produce subtly wrong hardware programming. The same tuple-shape anomaly appears for `MX6QDL_PAD_GPIO_6__ENET_IRQ`, so that entry deserves extra scrutiny. Because the file is long, sorted by pad rather than by peripheral, it is easy to miss that a peripheral’s valid route differs between silicon variants.

Study notes: Compare the same pad/function macro across `imx6dl` and `imx6q` to see where Quad adds IPU2 or changes daisy-chain values; that gives a fast view of SoC capability differences. This header behaves like generated hardware metadata, so regression review should focus on raw constant changes, not style.
