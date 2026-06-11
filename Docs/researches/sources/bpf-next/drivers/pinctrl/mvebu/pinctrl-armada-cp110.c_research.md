# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-cp110.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-cp110.c`
- Purpose: pinctrl definition for CP110-family blocks, with SoC-integration-dependent availability of MPPs across Armada 7K, Armada 8K CPS/CPM, and standalone CP115.
- Important symbols: variant enum (`V_ARMADA_7K`, `V_ARMADA_8K_CPM`, `V_ARMADA_8K_CPS`, `V_CP115_STANDALONE`), very large `armada_cp110_mpp_modes[]` table for MPP 0..62, `mvebu_pinctrl_assign_variant()`, and single regmap control `MPP_FUNC_CTRL(0, 62, NULL, mvebu_regmap_mpp_ctrl)`.
- Dependencies/config: DT matches `marvell,armada-7k-pinctrl`, `marvell,armada-8k-cpm-pinctrl`, `marvell,armada-8k-cps-pinctrl`, `marvell,cp115-standalone-pinctrl`; requires a parent device/regmap and allocates `struct mvebu_pinctrl_soc_info` dynamically.
- Integration role: unlike simpler MVEBU descriptors, probe rewrites each mode’s `setting->variant` field based on pin index ranges before handing the table to the common regmap probe path.
- Risks: `mvebu_pinctrl_assign_variant()` mutates the shared static `armada_cp110_mpp_modes[]` array on every probe, so multi-instance reuse depends on these writes being identical and non-racing; availability is encoded by hardcoded `case 0 ... 31`, `32 ... 38`, etc., so table drift would silently break variant filtering.
- Study notes: this file demonstrates a different variant strategy from Armada 39x: availability is assigned in probe by pin range, not baked into each table entry up front.
