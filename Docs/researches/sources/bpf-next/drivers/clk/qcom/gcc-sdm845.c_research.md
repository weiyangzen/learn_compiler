# Research: sources/bpf-next/drivers/clk/qcom/gcc-sdm845.c

Source group: `group-001147-dbc714056203`
Grouped report: `Docs/researches/groups/group-001147-dbc714056203_research.md`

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
