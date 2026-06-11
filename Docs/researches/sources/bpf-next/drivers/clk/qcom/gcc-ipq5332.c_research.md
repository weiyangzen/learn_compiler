# Research: sources/bpf-next/drivers/clk/qcom/gcc-ipq5332.c

Source group: `group-001132-04165eb14cae`
Grouped report: `Docs/researches/groups/group-001132-04165eb14cae_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-ipq5332.c`
Purpose: Qualcomm GCC clock-controller driver for the IPQ5332 SoC. It declares the clock tree, reset lines, and a small interconnect-clock mapping, then exposes them through `qcom_cc_probe()` as the provider for the DT compatible `qcom,ipq5332-gcc`.

Important symbols/configuration:
- PLL roots: `gpll0_main/gpll0/gpll0_div2`, `gpll2_main/gpll2`, `gpll4_main/gpll4`. These are the primary hardware roots feeding almost every downstream clock.
- Parent selection tables: `gcc_parent_map_*` plus matching `gcc_parent_data_*` encode mux register values and the corresponding framework-visible parents. This file relies heavily on those tables to reuse rate plans across peripherals.
- Rate generators: many `clk_rcg2` instances define allowed frequencies for UART, SPI, SDCC, PCIe, USB, QPIC, QDSS, LPASS, system/PCNOC/NSS buses. The `freq_tbl` contents are the ABI-relevant rate menu exported to consumers.
- Fixed/divider helpers: `gcc_qdss_tsctr_div{2,3,4,8,16}_clk_src`, `gcc_xo_div4_clk_src`, `gcc_system_noc_bfdcd_div2_clk_src`, `gcc_usb0_mock_utmi_div_clk_src`, `gcc_qdss_dap_div_clk_src`.
- PHY pipe muxes: `gcc_pcie3x2_pipe_clk_src`, `gcc_pcie3x1_0_pipe_clk_src`, `gcc_pcie3x1_1_pipe_clk_src`, `gcc_usb0_pipe_clk_src` bridge external DT-provided PHY pipe clocks into GCC.
- Global registration tables: `gcc_ipq5332_clocks[]`, `gcc_ipq5332_resets[]`, `gcc_ipq5332_hws[]`, `icc_ipq5332_hws[]`, and `gcc_ipq5332_desc` are the real exported contract.

Dependencies:
- Linux common clock framework and Qualcomm clock helpers via `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`.
- Reset support from `reset.h`.
- DT ABI from `dt-bindings/clock/qcom,ipq5332-gcc.h` and `dt-bindings/interconnect/qcom,ipq5332.h`.
- Interconnect sync through `icc_sync_state` and ICC clock-node mappings in `icc_ipq5332_hws`.

Integration role:
- Acts as the central provider for peripheral, bus, debug, PCIe, USB, SDCC, QPIC, LPASS, NSS, and UNIPHY clocks.
- Supplies reset controls for both block resets (`*_BCR`) and clock/assert resets (`*_ARES`), including sticky/pipe PCIe resets.
- Connects selected GCC clocks to interconnect paths so ICC can vote bus clocks indirectly.

Risks:
- The file is table-heavy and register-offset-sensitive; a wrong offset, parent-map encoding, or `BIT()` position silently misconfigures hardware.
- Several similarly named PLL symbols invert naming conventions (`gpll2_main` object exports clock named `"gpll2"`, while `gpll2` postdiv exports `"gpll2_main"`), which is easy to misread during maintenance.
- Many clocks reuse frequency tables across multiple peripherals; reuse is efficient but can hide peripheral-specific constraints.
- Pipe and delay-halt branches (`BRANCH_HALT_DELAY`) are especially hardware-sequencing-sensitive for PCIe/USB bring-up.
- `clk_rcg2_floor_ops` is used only for `gcc_sdcc1_apps_clk_src`; rate rounding behavior there differs from ordinary `clk_rcg2_ops`.

Study notes:
- Read this file as four layers: roots/parents, rate generators, branch consumers, then export tables.
- The most important ABI surface is not the individual struct definitions but the indices used in `gcc_ipq5332_clocks[]` and `gcc_ipq5332_resets[]`.
- For PCIe and USB, trace each path end-to-end: source RCG -> optional divider/mux -> branch gate -> reset map -> ICC entry if present.
- `gcc_ipq5332_probe()` is intentionally thin; almost all behavior is declarative in the static tables.
