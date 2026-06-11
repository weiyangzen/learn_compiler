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

## `sources/bpf-next/drivers/clk/qcom/gcc-ipq5424.c`
Purpose: GCC driver for IPQ5424, serving the same role as the IPQ5332 file but for a different SoC layout. It registers clocks, resets, and interconnect-backed clock votes for `qcom,ipq5424-gcc`.

Important symbols/configuration:
- PLL roots: `gpll0`, `gpll2`, `gpll4`, plus derived `gpll0_div2`, `gpll0_out_aux`, `gpll2_out_main`. Compared with IPQ5332, naming is more direct and includes explicit post-divider tables such as `post_div_table_gpll2_out_main`.
- `gpll4` carries `CLK_IGNORE_UNUSED`, documenting an integration quirk: boot firmware uses it even though no in-kernel consumer is yet declared.
- Parent maps/data again define mux encodings; here they support four PCIe controllers, dual USB mock-UTMI sources, QUPv3 serial blocks, SDCC ICE, and LPASS/NoC clocks.
- Core rate generators: `gcc_pcie{0..3}_axi_{m,s}_clk_src`, `gcc_pcie_aux_clk_src`, `gcc_qupv3_{i2c,spi,uart}*`, `gcc_sdcc1_*`, `gcc_usb0_*`, `gcc_usb1_mock_utmi_clk_src`, `gcc_qpic_*`, `gcc_qdss_*`, `gcc_system_noc_bfdcd_clk_src`, `gcc_pcnoc_bfdcd_clk_src`, `gcc_lpass_*`.
- Pipe ingress from DT PHYs: `gcc_pcie{0..3}_pipe_clk_src` and `gcc_usb0_pipe_clk_src`.
- Export/descriptor tables: `gcc_ipq5424_clocks[]`, `gcc_ipq5424_resets[]`, `gcc_ipq5424_hws[]`, `icc_ipq5424_hws[]`, `gcc_ipq5424_desc`.

Dependencies:
- Same Qualcomm clock framework pieces plus `common.h`, and explicit reset DT bindings from `dt-bindings/reset/qcom,ipq5424-gcc.h`.
- DT clock bindings from `dt-bindings/clock/qcom,ipq5424-gcc.h` and ICC node IDs from `dt-bindings/interconnect/qcom,ipq5424.h`.
- ICC integration is broader than IPQ5332, covering four PCIe channels and LPASS-related NoC paths.

Integration role:
- Central clock/reset provider for PCIe0-3, QUPv3 serial engines, SDCC1/ICE, USB0/USB1 support clocks, QPIC, NSS, LPASS, UNIPHY0-2, QDSS, and NoC fabrics.
- Exposes both block resets and a large set of `*_ARES`/bit resets, including PCIe sticky resets and subsystem debug/WCSS/Q6 reset bits.
- Provides ICC clock bindings so interconnect performance votes can translate into enabling the correct GCC bus/interface clocks.

Risks:
- This file mixes several naming domains (`CNOC`, `SNOC`, `ANOC`, `NSSNOC`, `UNIPHY`, `QUPV3`); mistakes are likely when mapping a consumer to the right bus clock.
- `gcc_usb0_pipe_clk` uses `halt_reg = 0x2c054`, the same register used by `gcc_usb0_mock_utmi_clk`; that may be correct for this hardware, but it is a spot worth double-checking because shared registers make review harder.
- `gcc_uniphy_sys_clk_src` uses `cmd_rcgr = 0x17090`, a register range also used in nearby NSS/UNIPHY logic; the placement is unusual enough to warrant careful cross-checking during bring-up.
- The reset table is very large and heterogeneous; consumers depend on exact bit semantics, so maintenance errors can create hard-to-debug boot failures.
- `gpll4` being forced on with `CLK_IGNORE_UNUSED` is a deliberate workaround; future cleanup must ensure a real consumer exists before removing it.

Study notes:
- Compared with IPQ5332, this SoC adds more PCIe lanes/controllers, a second USB mock-UTMI path, and richer QUPv3/LPASS coverage.
- The quickest way to understand it is to group by subsystem: PCIe0-3, QUPv3, storage, USB, debug, NoC/NSS.
- As with IPQ5332, the real exported interface is the descriptor tables, not the individual struct declarations.
- The probe path is minimal; all hardware behavior is encoded in the static clock/reset/interconnect metadata.
