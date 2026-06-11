# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sdm660.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sdm660.c`
- Purpose: Older-style GPUCC driver shared by `qcom,gpucc-sdm660` and `qcom,gpucc-sdm630`, with two generic alpha PLLs and a custom `clk_rcg2_gfx3d` source.
- Important symbols/config: `gfx3d_clk_src` is a `clk_rcg2_gfx3d` object rather than a plain `clk_rcg2`; PLL0 and PLL1 are configured to 800 MHz and 740 MHz in probe; `gpu_gx_gdsc` includes `cxcs` linkage to the GX clock CBCR.
- Dependencies: uses legacy-style parent naming (`xo`, `gcc_gpu_gpll0_clk`) and a more manual PLL config struct assembly in probe.
- Integration role: clocks are exported through `gpucc_sdm660_clocks[]`, resets through `gpucc_sdm660_resets[]`, then registered with `qcom_cc_really_probe()`.
- Risks/study notes: because `clk_rcg2_gfx3d` bundles child HW pointers and a custom op set (`clk_gfx3d_ops`), later refactors should not treat it as interchangeable with the newer shared `clk_rcg2` paths.
