# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm8650.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8650.c`
- Purpose: Qualcomm SM8650 GPU clock-controller driver registering GPU PLLs, root generators, branch clocks, resets, and two GPU power domains (`gpu_cx_gdsc`, `gpu_gx_gdsc`).
- Important symbols: `gpu_cc_pll0`/`gpu_cc_pll1` use Lucid Ole PLLs with explicit `alpha_pll_config`; `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, and `gpu_cc_hub_clk_src` define the programmable sources; `gpu_cc_sm8650_clocks[]` is the exported clock table keyed by DT binding IDs.
- Dependencies: relies on Qualcomm common clock helpers (`qcom_cc_map`, `qcom_cc_really_probe`), alpha PLL helpers, branch/RCG/divider ops, GDSC support, and DT binding enums from `qcom,sm8650-gpucc.h` and reset bindings.
- Integration role: probe maps the register block, programs both PLLs with `clk_lucid_ole_pll_configure()`, then exposes the controller through the generic QCOM CC descriptor; downstream GPU, GMU, hub, and SMMU consumers get clocks/resets by binding index.
- Risks: correctness is register-layout-sensitive; several clocks are `CLK_SET_RATE_PARENT`, so consumer rate changes can propagate into shared upstream sources; GX GDSC embeds multiple reset lines and special power-on handling, so wrong flags would affect bring-up or collapse sequencing.
- Study notes: this file is a good template for newer QCOM GPUCC drivers using two PLLs plus `gdsc_gx_do_nothing_enable`; compare the clock table and reset map against later SoCs to see what blocks were added or removed.
