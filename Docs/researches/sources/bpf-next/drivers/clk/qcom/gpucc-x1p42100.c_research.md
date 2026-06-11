# Research: sources/bpf-next/drivers/clk/qcom/gpucc-x1p42100.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-x1p42100.c`
- Purpose: GPUCC driver for X1P42100, structurally close to X1E80100 but with runtime PM and slightly different clock/reset layout.
- Important symbols: two Lucid Ole PLLs (`gpu_cc_pll0`, `gpu_cc_pll1`), GMU/FF/HUB RCGs, many branch clocks, two GDSCs, and a reset table keyed by reused `x1e80100` clock binding header but local reset enums.
- Dependencies: adds `pm_runtime` handling around the usual QCOM clock framework; includes `common.h` for `qcom_branch_set_clk_en()` and mapping/probe helpers.
- Integration role: probe explicitly enables runtime PM, resumes the device, maps the block, programs both PLLs, manually keeps `GPU_CC_CB_CLK`, `GPU_CC_CXO_AON_CLK`, and `GPU_CC_DEMET_CLK` enabled, registers the controller, then drops the runtime PM reference.
- Risks: probe has a careful PM unwind on mapping failure but always calls `pm_runtime_put()` after `qcom_cc_really_probe()`, so later register access must come through framework-managed runtime PM; the reused `x1e80100` clock binding include suggests ABI compatibility pressure and is worth checking when adding IDs.
- Study notes: this is a good example of a clock controller whose register access requires explicit power-up before probing, unlike older always-accessible GPUCC blocks.
