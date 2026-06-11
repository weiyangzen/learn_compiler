# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sc8280xp.c

Source group: `group-001126-cd29d9146864`
Grouped report: `Docs/researches/groups/group-001126-cd29d9146864_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sc8280xp.c`
- Purpose: very large dual-instance DISP_CC driver for SC8280XP, supporting `dispcc0` and `dispcc1` through separate descriptors selected by OF match data.
- Important symbols/configuration: each instance has three PLLs (`PLL0`, `PLL1`, `PLL2`) plus a `PLL1_OUT_EVEN` post-divider; there are separate per-instance parent-data arrays because internal PLL parents differ by instance; the clock tree covers two DSI byte/pclk/esc paths, four DP TX blocks, MDP/ROT/VSYNC/RSCC paths, and sleep clocks; `clkr_to_alpha_clk_pll()` is used in probe to recover PLL objects from descriptor clock slots and configure them generically.
- Dependencies/integration: beyond the normal Qualcomm clock framework headers, probe uses `pm_runtime`, `pm_clock`, and `pm_clk_add()` because the controller depends on an interface clock before register access; integration is split into two `qcom_cc_desc` objects and two GDSC arrays, with shared reset definitions and a final always-on XO enable at `0x605c`.
- Risks: this file is highly duplication-prone because both instances reuse the same register offsets with different object graphs; correctness depends on the descriptor arrays keeping `DISP_CC_PLL0/1/2` mapped to actual `clk_alpha_pll` objects, or the container cast in probe becomes invalid; PM error paths matter because register access is gated by runtime PM state.
- Study notes: this is the clearest example in the set of descriptor-selected multi-instance clock controller support, with runtime PM wrapped around PLL configuration and registration rather than relying on `use_rpm` in `qcom_cc_desc`.
