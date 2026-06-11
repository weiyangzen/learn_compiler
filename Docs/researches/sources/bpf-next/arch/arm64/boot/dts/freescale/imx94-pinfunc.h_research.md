# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx94-pinfunc.h

Source group: `group-000722-989ec83ccc1a`
Grouped report: `Docs/researches/groups/group-000722-989ec83ccc1a_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx94-pinfunc.h`

Purpose: i.MX94 pad control and mux binding header. Unlike the i.MX91/i.MX93 headers, this one contains both pad-config bitfield helpers and the large per-pad mux tuple table.

Important symbols/configuration:
- Pad config helpers define electrical settings as literal bitmasks:
  - Drive strength: `IMX94_DSE_X1`..`IMX94_DSE_X6`
  - Slew: `IMX94_FSEL_FAST`, `IMX94_FSEL_SLOW`
  - Pull-up/down: `IMX94_PU_*`, `IMX94_PD_*`
  - Open-drain: `IMX94_OD_*`
  - Hysteresis: `IMX94_HYS_*`
- `IMX94_PAD_*__*` macros still encode `<mux_reg conf_reg input_reg mux_mode input_val>`, but the function space is much richer than earlier SoCs: NETC Ethernet, ECAT, SINC, XBAR, FLEXPWM, XSPI master/slave, multiple FlexIO partitions, encoder diagnostics, observe pins, USB/PCIe/HSREQ signals.
- Most mux modes are small values, but some entries use high-bit encodings like `0x0100`, `0x0105`, `0x0200`; consumers must treat mux mode as opaque hardware encoding, not as a 3-bit alternate index.
- The register map starts at `mux_reg 0x0000`, `conf_reg 0x0304`, showing the pad config block is laid out differently from i.MX91/i.MX93.

Dependencies/integration role:
- Primary DTS include for i.MX94 pinctrl and pin configuration.
- The config bit macros are designed to be ORed into pin configuration cells alongside mux selections in DTS pinctrl nodes.
- Numeric values must align with the i.MX94 pinctrl driver and hardware register layout.

Risks:
- Highest binding complexity in this set: many subsystems share pads, including boot storage, debug, industrial Ethernet/ECAT, and safety-related signals.
- Nonstandard mux-mode encodings are easy to mishandle in tooling or reviews.
- The presence of both mux tuples and electrical config bits in one header increases the chance of conflating “which function” with “how the pad is electrically driven.”
- Multiple similarly named FlexIO namespaces (`FLEXIO1_3_1_*`, `FLEXIO2_4_1_*`, `FLEXIO1_3_3_*`) suggest partitioned IP instances; copy/paste mistakes would be hard to spot.

Study notes:
- Read this in two layers: first the reusable pad-config masks, then the pad/function tuples.
- Subsystem clustering is strong: DAP/JTAG first, then GPIO/UART/I2C/SPI/audio, then large NETC/ECAT Ethernet banks, then SD/XSPI and standard peripheral pads.
- This file exposes how much broader i.MX94’s industrial/automotive IO matrix is compared with i.MX91/i.MX93.
