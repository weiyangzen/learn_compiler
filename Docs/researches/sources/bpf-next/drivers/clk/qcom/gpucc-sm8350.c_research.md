# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm8350.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8350.c`
- Purpose: Larger SM8350 GPUCC driver with dual LUCID 5LPE PLLs, HUB divider tree, QDSS support clocks, MND1X outputs, resets, and GDSCs.
- Important symbols/config: `gpu_cc_pll0`/`gpu_cc_pll1` are both configured in probe; `gpu_cc_hub_clk_src` plus `hub_ahb_div`/`hub_cx_int_div` build the management side; QDSS clocks (`cx_qdss_*`, `gx_qdss_tsctr`) are explicit branches.
- Dependencies: uses a shared parent-data object for TCXO and the usual Qualcomm helpers.
- Integration role: compared with leaner drivers, this one exports much more debug/instrumentation-related ABI through the clock table.
- Risks/study notes: probe only configures PLLs and registers the block, with no extra always-on tweaks; if silicon requires them, they are not visible here.
