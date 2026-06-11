## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx91-pinfunc.h`

Purpose: machine-readable pad mux table for i.MX91 DTS code. Each macro expands to the 5-cell tuple documented in the header, so board `.dts/.dtsi` pinctrl entries can select a pad function without hardcoding register offsets.

Important symbols/configuration:
- Every `MX91_PAD_*__*` macro encodes `<mux_reg conf_reg input_reg mux_mode input_val>`.
- Naming is `PAD__FUNCTION`, with one pad producing multiple alternate functions such as GPIO, UART, I2C, SPI, SAI, USDHC, ENET, JTAG, FLEXIO, CAN, PDM, TPM.
- `input_reg == 0x0000` usually means no daisy-chain input select is needed; nonzero `input_reg` plus `input_val` identify routed input paths.
- The file is pure data: no helper macros besides the include guard and tuple comment.

Dependencies/integration role:
- Intended for inclusion by Freescale/NXP arm64 DTS sources under the Linux pinctrl binding model.
- Numeric fields must match the SoC pinctrl driver/register layout; DTS consumers rely on exact values rather than symbolic decoding logic here.

Risks:
- ABI-like fragility: changing tuple order, register offsets, or numeric IDs would silently break board pinctrl configurations.
- Large generated tables are typo-prone; duplicated functions on different pads with different `input_val` settings are easy to misread.
- Some functions appear on debug/JTAG pads and storage/network pads, so board authors can accidentally disable critical debug or boot paths.

Study notes:
- This is structurally a binding header, not executable logic.
- Read it by subsystem clusters: early pads cover DAP/JTAG and GPIO; later blocks cover ENET, SD/USDHC, I2C/UART/PDM/SAI.
- Compare with `imx93-pinfunc.h`: i.MX91 keeps the same overall schema but uses different register addresses and some different function inventory.

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx93-pinfunc.h`

Purpose: equivalent pin multiplexing header for i.MX93. It serves the same DTS-facing role as the i.MX91 file: stable symbolic names for raw mux/config/input tuples.

Important symbols/configuration:
- `MX93_PAD_*__*` macros again encode `<mux_reg conf_reg input_reg mux_mode input_val>`.
- The file is broad but regular: alternate functions cover GPIO, LPI2C, LPUART, LPSPI, TPM, PDM, SAI, USDHC, ENET, CAN, SPDIF, MQS, FLEXIO, JTAG.
- Notable encoding detail: some `mux_mode` values are not small sequential alternates (`0x10`, `0x11`, `0x16` appear repeatedly), so consumers must treat these as opaque hardware values, not enum ordinals.
- Symbol naming is slightly normalized relative to i.MX91 in places (`GPIO2_IO00`, `MEDIAMIX_CAM_DATA00`, `FLEXIO1_FLEXIO00`), which matters for grep-based comparison.

Dependencies/integration role:
- Consumed by DTS/pinctrl definitions for i.MX93 boards.
- Couples directly to the SoC pin controller’s mux register map and daisy-chain input selection registers.

Risks:
- Numeric compatibility matters more than naming; even harmless-looking renames can break downstream DTS includes.
- Cross-SoC copy/paste is dangerous: the structure matches i.MX91, but addresses, mux modes, and input select registers differ.
- Inconsistent naming across functions (`ENET1_*` vs `ENET_QOS_*`, `S400_UART_*`) can hide semantic differences when auditing board pinmux.

Study notes:
- This file looks like generated silicon description data.
- The fastest way to understand it is by pattern: fixed pad offset progression, repeated alternate-function slots, sparse nonzero `input_reg` only for input-capable routes.
- When comparing to i.MX91, focus on register/value deltas and added/removed functions rather than line-by-line naming.

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx94-clock.h`

Purpose: numeric clock ID binding header for i.MX94. It gives DTS and other binding consumers stable integer identifiers for clocks exposed by the i.MX94 clock provider.

Important symbols/configuration:
- `IMX94_CLK_*` constants are sequential integer IDs from `0` to `182`.
- Early IDs define roots/plls/pfds (`EXT`, `24M`, `FRO`, `SYSPLL1_*`, `AUDIOPLL*`, `ARMPLL_*`, `DRAMPLL`, `HSIOPLL`, `LDBPLL`).
- Middle ranges group clock consumers by domain: AON/peripheral clocks, CPU/NoC/DRAM/display/HSIO, NETC/ENET/MAC, wakeup, FlexIO/SAI/UART/I2C/SPI/CAN/USDHC/XSPI.
- `IMX94_CLK_RESERVED18`..`23` preserve holes in the numbering, indicating intentional ABI stability or forward allocation.
- Tail IDs include selector-style entries (`IMX94_CLK_SEL_*`) and `IMX94_CLK_NPU_CGC`, so the namespace is not limited to simple leaf clocks.

Dependencies/integration role:
- Meant for device tree `clocks = <&provider ID>` references and any in-kernel code sharing the DT binding namespace.
- Numeric order is the interface: clock drivers and DTS must agree exactly on these IDs.

Risks:
- Reordering or deleting IDs is a binding break, even if names look unused.
- Mixed object types in one enum space (roots, derived clocks, selectors, CGC gates) make misuse possible if consumers assume uniform semantics.
- Reserved slots imply future-proofing; reusing them incorrectly would break compatibility expectations.

Study notes:
- Treat this as a DT ABI contract, not a convenience enum.
- The grouping reveals the SoC clock topology at a high level even without the driver: PLL roots first, then domain/peripheral outputs, then selector/control-style IDs.
- When reviewing future patches, the main question is “does numeric stability remain intact?”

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
