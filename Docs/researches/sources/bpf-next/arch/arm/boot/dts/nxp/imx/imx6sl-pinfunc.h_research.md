# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6sl-pinfunc.h

Source group: `group-000687-3950e59320e8`
Grouped report: `Docs/researches/groups/group-000687-3950e59320e8_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6sl-pinfunc.h`

Purpose: Pin-function definition header for i.MX6 SoloLite. Like the other two files, it provides DTS-friendly symbolic names for pad mux tuples, but the visible peripheral mix is distinct: EPDC/SPDC, LCD, FEC, ECSPI, keypad, SD, UART, and HSIC are prominent.

Important symbols/configuration: Macros are named `MX6SL_PAD_*__*`, matching the SoloLite namespace directly. The header shows much denser EPDC/SPDC and LCD routing than the other files, which fits an e-paper/display-oriented SoC variant. Alternate functions frequently include storage/card-detect, FEC Ethernet signals, CSI camera signals, and UART handshakes on the same pad, making the mux topology especially multiplexed. Include guard is `__DTS_IMX6SL_PINFUNC_H`.

Dependencies: Same DTS/pinctrl dependency pattern as the other headers. Consumers rely on the stable tuple contract and on the pinctrl driver interpreting `mux_reg`, `conf_reg`, daisy `input_reg`, `mux_mode`, and `input_val` correctly.

Integration role: This file is the board-description interface for SoloLite pad selection. It is especially central for display-heavy boards because EPDC/LCD signal groups are encoded here rather than repeated as raw offsets in DTS.

Risks: SoloLite’s pads carry many unrelated roles, so board-level conflicts are easy to create, especially between display, storage, UART, and FEC uses. Some macros present dual TX/RX or CTS/RTS definitions on the same pad with only `input_val` differences, which is easy to misread during manual DTS authoring. Because this is pure constant data, bad values can survive review unless checked against the reference manual or generator source.

Study notes: The EPDC/SPDC block is the best entry point for understanding SoloLite-specific hardware priorities; it is much more extensive than in the other headers. The macro naming convention remains consistent across the family, so once the tuple format is internalized, the main learning task is recognizing which alternate functions are actually unique to this SoC versus reused across i.MX6 variants.
