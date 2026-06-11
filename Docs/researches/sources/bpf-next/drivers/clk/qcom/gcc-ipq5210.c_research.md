# Research: sources/bpf-next/drivers/clk/qcom/gcc-ipq5210.c

Source group: `group-001131-2362e774c3dd`
Grouped report: `Docs/researches/groups/group-001131-2362e774c3dd_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-ipq5210.c`
- **Purpose:** GCC driver for IPQ5210, covering GPLL sources, PCIe, USB, NSS/NSSNOC, QUPv3 serial engines, SDCC, QPIC, LPASS, PON, and UNIPHY blocks.
- **Important symbols/configuration:** `gpll0_main`, `gpll2_main`, and `gpll4_main` use EVO alpha-PLL register layouts; `gpll0_div2`, `gcc_xo_div4_clk_src`, and `gcc_pon_tm_div_clk_src` are helper fixed-factor clocks exported through `gcc_ipq5210_hws[]`. Parent selection is encoded through numbered `gcc_parent_map_*` / `gcc_parent_data_*` tables. `clk_regmap_phy_mux` is used for PCIe and USB pipe clocks, unlike the regular muxes in IPQ5018. `gpll4_main` and `gcc_pcnoc_bfdcd_clk_src` are marked effectively critical due to bootloader/kernel-consumer gaps noted in comments.
- **Dependencies:** Uses the same Qualcomm common clock stack as the other files, but with `CLK_ALPHA_PLL_TYPE_DEFAULT_EVO`. DT bindings come from `qcom,ipq5210-gcc.h` and the reset header. Registration is simpler than IPQ5018: `gcc_ipq5210_probe()` just calls `qcom_cc_probe()`.
- **Integration role:** This file is the SoC-local graph definition matched by `"qcom,ipq5210-gcc"`. It supplies the clock topology and reset map consumed by drivers for PCIe, USB, MDIO/GEPHY, NSS, QUPv3, SDCC, LPASS, and related subsystems.
- **Risks:** Several parent maps distinguish “main” vs “aux” outputs, but some parent-data entries reuse the same exposed `gpll0.clkr.hw` object for both semantic slots, so readers need to verify how much of that distinction is encoded only in mux values. Many reset entries piggyback on branch control registers with bit `2`, so misuse of reset IDs versus clock gates could be hard to diagnose. As with the other files, the design is extremely table-driven; off-by-one errors in arrays or binding enums would be structurally dangerous.
- **Study notes:** The important pattern here is how newer Qualcomm GCC drivers minimize custom logic and instead compose standard helpers: PLLs, fixed factors, RCGs, PHY muxes, then branch gates. Compared with IPQ4019, there is almost no bespoke rate code; complexity is in declarative topology and reset coverage.
