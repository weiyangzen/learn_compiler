# Research: sources/bpf-next/drivers/clk/qcom/clk-cpu-8996.c

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-cpu-8996.c`
- Implements the MSM8996 APCC CPU clock topology for power/perf clusters, including primary PLLs, alternate PLLs, SMUX/PMUX routing, low-rate PLL/2 operation, and ACD initialization.
- Important symbols are the custom primary/alternate PLL register maps, `hfpll_config` / `altpll_config`, `clk_cpu_8996_pmux_*` ops, the 600 MHz `DIV_2_THRESHOLD`, and `qcom_cpu_clk_msm8996_acd_init()` which writes Kryo L2 indirect registers and SSSCTL.
- Risks/study notes: correctness depends on notifier ordering during rate changes; alternate PLLs are explicitly prepared/enabled as escape parents; ACD init is cluster-affinity-sensitive and guarded only by a local spinlock; notifier registration return values are not checked in `qcom_cpu_clk_msm8996_register_clks()`.
