## `sources/bpf-next/drivers/clk/qcom/gcc-sdm660.c`
Purpose: Qualcomm GCC driver for SDM630/SDM660. It declares the SoC clock tree, reset lines, and GDSCs, then registers them through the common QCOM clock-controller path.

Important symbols/configuration:
- Root sources are `xo`, `gpll0/gpll1/gpll4`, plus `gpll0_early_div` and `gpll1_early_div`; these feed most downstream RCGs.
- The file is dominated by `parent_map`/`clk_parent_data` arrays and `freq_tbl` tables, then `clk_rcg2` sources for BLSP I2C/SPI/UART, GP clocks, HMSS, PDM, QSPI, SDCC, UFS, and USB.
- Consumer-visible gates are `clk_branch` instances such as `gcc_blsp*`, `gcc_sdcc*`, `gcc_ufs_*`, `gcc_usb*`, with many using `CLK_SET_RATE_PARENT`.
- Power/reset description lives in `gcc_sdm660_gdscs[]`, `gcc_sdm660_resets[]`, `gcc_sdm660_regmap_config`, and `gcc_sdm660_desc`.
- Probe path uses `qcom_cc_map()`, sets `HMSS_AHB_CLK_SLEEP_ENA` via `regmap_update_bits(regmap, 0x52008, BIT(21), BIT(21))`, then calls `qcom_cc_really_probe()`.

Dependencies/integration role:
- Depends on the Linux common clock framework and QCOM helpers from `common.h`, `clk-regmap.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `gdsc.h`, and `reset.h`.
- DT integration is through `qcom,gcc-sdm630` / `qcom,gcc-sdm660` compatibles and numeric IDs from `dt-bindings/clock/qcom,gcc-sdm660.h`.
- `gcc_sdm660_clocks[]` is the ABI bridge from DT clock IDs to concrete `clk_regmap` objects.

Risks:
- Large volume of hand-coded register offsets and near-duplicated BLSP/UFS/USB definitions makes copy/paste mistakes easy.
- Several clocks are marked `CLK_IS_CRITICAL` or `CLK_IGNORE_UNUSED`; changing these is high-risk because comments already note crash sensitivity for MMSS.
- Fractional rates in `freq_tbl` entries and special halt modes (`BRANCH_HALT_SKIP`, `BRANCH_HALT_DELAY`, `BRANCH_VOTED`) mean refactors must preserve exact hardware semantics.

Study notes:
- Read this as a pattern: PLL/root sources -> parent maps -> RCG source clocks -> branch gates -> GDSCs/resets -> `qcom_cc_desc` -> probe.
- BLSP blocks are repetitive and good anchors for understanding how one source/gate pair scales across many peripherals.
- The file is data-heavy; behavior is mostly in framework ops selected per clock (`clk_rcg2_ops`, `clk_rcg2_floor_ops`, `clk_branch2_ops`, PLL ops).

## `sources/bpf-next/drivers/clk/qcom/gcc-sdm845.c`
Purpose: GCC driver for SDM845, with variant support for SDM670 in the same source. It models clocks, resets, power domains, and DFS-enabled RCGs for both compatibles.

Important symbols/configuration:
- PLL roots are `gpll0`, `gpll4`, `gpll6`, plus postdiv `gpll0_out_even`; parent topology is encoded in multiple numbered `gcc_parent_map_*` / `gcc_parent_data_*` sets.
- Major RCG groups cover CPU support clocks, GP clocks, PCIe, QSPI, PDM, QUPv3 wrap serial engines, SDCC, TSIF, UFS card/UFS PHY, USB3 primary/secondary, and voltage-sensor control.
- Two clock catalogs exist: `gcc_sdm670_clocks[]` and `gcc_sdm845_clocks[]`; variant-specific child branches (`gcc_sdm670_cpuss_rbcpr_clk`, `gcc_sdm670_sdcc4_apps_clk`) swap only the source clock table while preserving exposed clock names.
- `gcc_dfs_clocks[]` registers DFS support for all QUPv3 wrap0/wrap1 serial-engine source clocks via `DEFINE_RCG_DFS(...)`.
- Probe maps registers, disables GPLL0 active inputs to MMSS/GPU using MISC writes to `0x09ffc` and `0x71028`, registers DFS, picks the descriptor from `of_device_get_match_data()`, then probes.

Dependencies/integration role:
- Uses standard QCOM clock-controller infrastructure plus alpha PLL, RCG, branch, reset, and GDSC helpers.
- DT binding IDs come from `qcom,gcc-sdm845.h`; the match table selects `gcc_sdm670_desc` for `qcom,gcc-sdm670` and `gcc_sdm845_desc` for `qcom,gcc-sdm845`.
- `gcc_sdm845_resets[]`, `gcc_sdm670_gdscs[]`, and `gcc_sdm845_gdscs[]` expose reset/power-domain control alongside clocks, so this file is a central SoC integration point.

Risks:
- Variant sharing is subtle: SDM670 and SDM845 reuse most definitions but diverge in selected clock arrays and some frequency tables; using the wrong descriptor silently changes runtime rates.
- Many clocks are `CLK_IS_CRITICAL`, some are guarded by `CONFIG_SDM_LPASSCC_845`, and several branches use hardware clock gating fields (`hwcg_reg`, `hwcg_bit`), so cleanup can break boot or low-power behavior.
- DFS registration couples this driver to dynamic frequency switching for QUPv3; changing those source definitions affects serial/I2C/SPI runtime behavior beyond simple boot enablement.

Study notes:
- This file is a good example of a multi-SoC driver that shares register layout but swaps descriptor data.
- The QUPv3 sections show a reusable pattern: shared freq table + per-instance `clk_init_data` + per-instance branch gate.
- The `*_gdsc` and reset sections are smaller than the clock section but are just as important for peripheral bring-up ordering.

## `sources/bpf-next/drivers/clk/qcom/gcc-sdx55.c`
Purpose: GCC driver for the SDX55 modem platform. It registers PLL roots, peripheral clock sources/gates, resets, and three power domains.

Important symbols/configuration:
- Root generation is built from `gpll0`, `gpll4`, `gpll5` and even postdiv outputs `gpll0_out_even` / `gpll4_out_even`, using `CLK_ALPHA_PLL_TYPE_LUCID`.
- Parent selection is encoded in `gcc_parent_map_{0,2,3,4,5}` and matching `gcc_parents_*`; these feed BLSP, UART, CPU support, EMAC, GP, PCIe, PDM, SDCC, and USB RCGs.
- Notable source tables include `gcc_emac_clk_src`, `gcc_emac_ptp_clk_src`, `gcc_pcie_rchng_phy_clk_src`, `gcc_usb30_master_clk_src`, and `gcc_usb3_phy_aux_clk_src`, reflecting SDX55’s modem/PCIe/USB focus.
- Branch gates cover peripheral consumer clocks (`gcc_eth_*`, `gcc_pcie_*`, `gcc_usb*`, BLSP serial, SDCC, CE1, etc.) and are exported via `gcc_sdx55_clocks[]`.
- Probe forces some clocks on: `qcom_branch_set_clk_en(regmap, 0x6d008)` and sets bits 21/22 in the same register for `GCC_CPUSS_AHB_CLK` and `GCC_CPUSS_GNOC_CLK`, then calls `qcom_cc_really_probe()`.

Dependencies/integration role:
- Integrates with the same QCOM common clock stack and DT binding IDs from `qcom,gcc-sdx55.h`.
- `gcc_sdx55_resets[]` exposes modem-relevant reset controls for EMAC, PCIe, USB30, USB3 PHY, and QUSB2 PHY.
- `usb30_gdsc`, `pcie_gdsc`, and `emac_gdsc` are the visible power domains tied into the descriptor.

Risks:
- The driver relies heavily on fixed register offsets and handwritten repetitive branch definitions; maintenance errors are likely in offset/mask pairing.
- Always-on clock programming in probe is policy, not just description; changes here can alter boot stability and power behavior.
- Some source tables are reused broadly (`ftbl_gcc_gp1_clk_src`, UART tables), so modifying one table can unintentionally affect multiple peripherals.

Study notes:
- Compared with the SDM845 file, this driver is narrower and easier to trace end-to-end.
- A useful reading path is PLL roots -> BLSP/UART clocks -> EMAC/PCIe/USB specialty clocks -> branch gates -> resets/GDSCs -> probe.
- The presence of both main and even PLL outputs is central to understanding how the frequency tables reach common transport rates like 25/50/100/200 MHz.
