# Research: sources/bpf-next/drivers/clk/qcom/gcc-ipq8074.c

Source group: `group-001134-9eb34755eb0e`
Grouped report: `Docs/researches/groups/group-001134-9eb34755eb0e_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-ipq8074.c`

- **Purpose:** Qualcomm GCC driver for IPQ8074. The file is a large table-driven description of clock sources, branch gates, reset lines, and USB power domains exposed by the SoC’s global clock controller.
- **Important symbols/configuration:**  
  `P_*` parent enums define mux input identities; `gpll0/2/4/6`, `ubi32_pll`, and `nss_crypto_pll` are the main PLL roots; many `freq_tbl`/`freq_multi_tbl` tables define legal rates for BLSP, PCIe, USB, SDCC, NSS, crypto, and GP clocks; `clk_rcg2`, `clk_branch`, `clk_regmap_div`, and `clk_regmap_mux` instances turn those into exported GCC clock IDs; `gcc_ipq8074_clks[]`, `gcc_ipq8074_resets[]`, `gcc_ipq8074_gdscs[]`, and `gcc_ipq8074_hws[]` are the registration payload.
- **Dependencies:** Linux common clock framework, Qualcomm clock helpers (`common.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-regmap-*`, `gdsc.h`, `reset.h`), and DT bindings from `qcom,gcc-ipq8074.h`. External parents are referenced by firmware names such as `xo`, `sleep_clk`, PCIe pipe clocks, USB3 PHY pipe clocks, UNIPHY clocks, and bias PLL clocks.
- **Integration role:** This is the SoC-level provider for peripheral clocks/resets used by BLSP, PCIe, USB, SDCC, QPIC, crypto, NSS, and UNIPHY blocks. `gcc_ipq8074_probe()` maps the regmap, applies a UBI32 Huayra PLL workaround (`regmap_update_bits(..., 0x2501c, BIT(26), BIT(26))`), programs `ubi32_pll_main` and `nss_crypto_pll_main`, then hands the descriptor to `qcom_cc_really_probe()`.
- **Risks / sharp edges:**  
  The file is heavily index-driven, so mismatches between parent maps, clock arrays, and DT binding IDs would silently miswire clocks. Many clocks are marked `CLK_IS_CRITICAL`, making rate/parent changes high impact. Fractional divisors appear in `F()`/`C()` entries (`12.5`, `4.5`, `3.5`), so macro semantics matter. Halt behavior varies (`BRANCH_HALT_VOTED`, `BRANCH_HALT_DELAY`, custom halt bits), which makes enable/disable behavior hardware-specific.
- **Study notes:** Read from the bottom up: descriptor/probe first, then PLL roots, then parent maps and rate tables, then the branch clocks that export public GCC IDs. The NSS/UNIPHY area is the most specialized part, especially the port 5/6 `freq_multi_tbl` selectors and the UBI/NOC clock tree.
