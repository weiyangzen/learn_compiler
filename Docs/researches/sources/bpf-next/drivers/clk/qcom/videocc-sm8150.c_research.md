# Research: sources/bpf-next/drivers/clk/qcom/videocc-sm8150.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8150.c`
Purpose: SM8150 VideoCC driver with a Trion PLL, iris/core branches, resets, GDSCs, and explicit runtime PM wrapping.

- Important symbols: `video_pll0_config` for Trion PLL; `video_cc_sm8150_resets[]` exposes BCR/ARES controls; `probe()` enables runtime PM, resumes the device, configures PLL, sets XO always-on via `regmap_update_bits()`, then probes.
- Dependencies: QCOM clock/reset/GDSC framework plus Linux PM runtime.
- Integration role: unlike simpler drivers, this one ensures the controller block is powered during register access, then publishes clocks, resets, and power domains.
- Risks: manual `pm_runtime_put_sync()` error unwinding must stay paired with resume; direct magic-address XO enable is fragile; only a subset of video clocks are modeled compared with later SoCs.
- Study notes: this file is the first in the set where power management is part of probe correctness, not just optional infrastructure.
