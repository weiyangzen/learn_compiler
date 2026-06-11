# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sar2130p.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sar2130p.c`
- Purpose: GPUCC driver for `qcom,sar2130p-gpucc`, with two LUCID_OLE PLLs, FF/GMU/HUB routing, and explicit reset bindings from both clock and reset DT headers.
- Important symbols/config: PLL0/PLL1 are configured for 470 MHz and 440 MHz base outputs; `gpu_cc_gmu_clk_src` allows TCXO plus two PLL-derived GMU rates; `gpu_gx_gdsc` carries three reset lines and a custom `power_on`.
- Dependencies: standard Qualcomm clock/GDSC/reset stack; probe uses `dev_err_probe()` on mapping failure and `qcom_branch_set_clk_en()` to force-enable a raw CBCR.
- Integration role: after PLL programming, probe keeps `GPU_CC_DEMET_CLK` always on via address `0x900c`, then registers the block.
- Risks/study notes: `gpu_cc_hub_clk_src` reuses `ftbl_gpu_cc_ff_clk_src` instead of its own frequency table, which may be intentional but is easy to overlook during rate-table audits.
