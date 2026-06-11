# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx94-clock.h

Source group: `group-000722-989ec83ccc1a`
Grouped report: `Docs/researches/groups/group-000722-989ec83ccc1a_research.md`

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
