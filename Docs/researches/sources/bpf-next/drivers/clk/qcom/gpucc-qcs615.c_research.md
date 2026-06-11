# Research: sources/bpf-next/drivers/clk/qcom/gpucc-qcs615.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-qcs615.c`
- Purpose: GPUCC driver for `qcom,qcs615-gpucc`, featuring two PLLs plus explicit fixed-factor CRC divider clocks exposed through `clk_hws`.
- Important symbols/config: `gpu_cc_pll0`/`gpu_cc_pll1` use slew-capable default alpha PLLs; `crc_div_pll0`/`crc_div_pll1` model the Clock Ramp Controller divide-by-2 outputs; `clk_qcs615_regs_crc_configure()` applies CRC enable/bypass programming and GMU wake/sleep settings.
- Dependencies: standard Qualcomm clock framework plus `driver_data` hooks in `qcom_cc_driver_data` for `alpha_plls`, critical CBCRs, and custom register programming.
- Integration role: unlike many drivers, non-`clk_regmap` `clk_hw` objects are exported through `gpu_cc_qcs615_hws[]`; consumers can reference CRC-divided clocks even though they are not branch/regmap clocks.
- Risks/study notes: CRC programming is partly raw-register based (`0x1028`, `0x1024`), so matching silicon documentation matters; `gpu_cc_gx_gfx3d_clk` uses `BRANCH_HALT_SKIP`, which can hide halt-state visibility during debug.
