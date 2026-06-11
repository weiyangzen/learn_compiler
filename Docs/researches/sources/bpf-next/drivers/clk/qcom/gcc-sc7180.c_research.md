# Research: sources/bpf-next/drivers/clk/qcom/gcc-sc7180.c

Source group: `group-001144-2486ebb74ee1`
Grouped report: `Docs/researches/groups/group-001144-2486ebb74ee1_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sc7180.c`

- Purpose: GCC driver for the SC7180 SoC. It defines the Global Clock Controller topology, resets, and GDSCs, then registers them for `"qcom,gcc-sc7180"`.
- Important symbols/configuration: root PLLs are `gpll0/1/4/6/7` using FABIA PLL ops, with `gpll0_out_even` and a fixed-factor exported clock `gcc_pll0_main_div_cdiv`. Unlike the newer files, parent data mostly uses firmware names such as `"bi_tcxo"` and `"sleep_clk"` instead of DT index enums. `gcc_sc7180_hws[]` exposes the fixed-factor clock, while `gcc_sc7180_clocks[]`, `gcc_sc7180_resets[]`, `gcc_sc7180_gdscs[]`, and `gcc_sc7180_desc` form the exported clock/reset/power ABI.
- Dependencies: Linux CCF plus Qualcomm helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`. External integration relies on the dt-binding IDs in `qcom,gcc-sc7180.h`.
- Integration role: the file covers CPUSS, QUPv3 wrappers, SDCC1/2, UFS PHY, USB3 primary, QSPI, CE1, NPU, MSS, LPASS, camera/display/video, and related fabric clocks. Probe performs three direct `regmap_update_bits()` writes to disable GPLL0 active inputs to MM/NPU/GPU paths, forces several core fabric/XO clocks on, registers DFS for QUPv3 serial clocks, and finally publishes the provider.
- Risks: this driver mixes ordinary gates, critical clocks (`CLK_IS_CRITICAL` on CPUSS-related AHB paths), direct misc-register programming, and always-on branch enables; small mistakes can break boot or low-power behavior. The visible comments around CPUSS clocks indicate hard requirements, not optional tuning. The parent-data style also means firmware clock-name compatibility matters alongside register definitions.
- Study notes: this file is useful as an older Qualcomm GCC style reference. Compared with SA8775P/SAR2130P, it exports an extra `clk_hw` for a fixed-factor divider, uses more firmware-named parents, and embeds more explicit subsystem policy in probe-time register writes.
