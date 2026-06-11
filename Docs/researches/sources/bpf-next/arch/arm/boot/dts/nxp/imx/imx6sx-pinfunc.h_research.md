# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6sx-pinfunc.h

Source group: `group-000688-bc2f899cab46`
Grouped report: `Docs/researches/groups/group-000688-bc2f899cab46_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6sx-pinfunc.h`

Purpose: same role as the i.MX6SLL header, but for i.MX6 SoloX. It defines DTS pin-function macros as 5-cell IOMUX tuples for board pinctrl configuration. Compared with `imx6sll-pinfunc.h`, this table exposes a broader mux space, including extra debug/test/trace, WEIM, QSPI, dual ENET, VADC, MLB, SAI/ESAI, and LCDIF2-oriented options.

Important symbols/configuration: core symbols follow `MX6SX_PAD_<PAD>__<FUNC>`. The table includes many multiplexed alternatives per pad, often extending to mux modes `0x8`/`0x9`, which reflects SoloX’s denser function matrix. The most notable inline documentation is the `ENET1_TX_CLK__ENET1_REF_CLK1` block: it records a silicon/workaround detail requiring SION for a specific ENET reference-clock output path, and warns about side effects on other input users of that pin. At the end, there is a compatibility layer of deprecated alias macros such as `...__UART1_RX` mapping to explicit `...__UART1_DCE_RX` or `...__UART1_DTE_RX`; these preserve older DTS naming while steering users toward the clearer DCE/DTE forms.

Dependencies and integration role: this header is part of the arm DTS source interface for SoloX boards. Device-tree sources include or transitively consume it when defining `fsl,pins` arrays for the SoC pinctrl driver. The alias block means it also carries backward-compatibility obligations for existing DTS consumers, not just raw register data.

Risks: DCE/DTE ambiguity is higher here because both the explicit names and deprecated aliases coexist; an older alias can hide whether the board expects host-style or peripheral-style UART wiring. The ENET reference-clock note highlights that some mux choices are not self-sufficient and may require separate GPR configuration plus SION handling; using the macro alone can be insufficient. Because the table contains many test/debug-only alternates (`ANATOP_TEST*`, `PCIE_CTRL_DEBUG_*`, `SDMA_DEBUG_*`, `MMDC_DEBUG_*`, etc.), accidental selection could route pins away from functional peripherals with little compile-time signal. The deprecated aliases are also a maintenance risk because they normalize older terminology instead of forcing call sites to be explicit.

Study notes: the header has two layers worth learning separately: the main pad-function table and the trailing alias shim. For practical DTS work, prefer the explicit `DCE`/`DTE` macros and treat the old `UARTx_RX/TX/RTS_B/CTS_B` defines as compatibility only. The ENET1 TX clock comment is the one place where the file carries behavioral knowledge beyond raw pin data, so it is worth remembering when debugging RMII/RGMII clocking on SoloX.
