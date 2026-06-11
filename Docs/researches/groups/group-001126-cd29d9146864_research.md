## `sources/bpf-next/drivers/clk/qcom/dispcc-kaanapali.c`
- Purpose: Qualcomm DISP_CC driver for the Kaanapali display clock controller; it declares the full clock tree, power domains, resets, and probe glue for `qcom,kaanapali-dispcc`.
- Important symbols/configuration: three PLLs (`disp_cc_pll0/1/2`) with two PLL families (`taycan_eko_t`, `pongo_eko_t`); many parent maps/data arrays encode DT parent ordering and mux select values for four DP PHYs plus two DSI PHYs; major RCGs cover `esync*`, `mdss_ahb`, `byte*`, `dptx[0-3]_{aux,link,pixel*}`, `esc*`, `mdp`, `pclk*`, `vsync`, and `osc`; `clk_kaanapali_regs_configure()` sets `DISP_CC_MISC_CMD` bit 4 to enable MDP clock gating.
- Dependencies/integration: depends on Qualcomm common clock framework helpers in `common.h`, PLL/branch/RCG/divider ops headers, `gdsc.h`, `reset.h`, and the DT binding IDs from `qcom,kaanapali-dispcc.h`; integration is descriptor-driven via `qcom_cc_probe()` with `use_rpm = true` and `qcom_cc_driver_data`.
- Risks: this file is table-heavy and index-sensitive; sparse parent-map values like `3/4/6` must match hardware mux encoding exactly, and the clock arrays must stay aligned with DT binding enums; multiple rates reuse the same parent/divider encoding, so rate-table intent should be cross-checked against framework semantics rather than assumed from the literal numbers alone.
- Study notes: this is a current “full-featured” DISP_CC pattern with internal PLL registration delegated through `driver_data`, explicit critical CBCR keepalive list, and two GDSCs (`core`, `core_int2`) using hardware-triggered control.

## `sources/bpf-next/drivers/clk/qcom/dispcc-milos.c`
- Purpose: DISP_CC driver for the smaller Milos display block; structurally similar to newer Qualcomm drivers but with a much narrower clock tree.
- Important symbols/configuration: one `LUCID_OLE` PLL (`disp_cc_pll0`); parent maps cover one DSI PHY, one DP PHY, GCC display GPLL0, and sleep/XO sources; key RCGs are `mdss_ahb`, `byte0`, `dptx0_{aux,link,pixel0,pixel1}`, `esc0`, `mdp`, `pclk0`, `vsync`, `sleep_clk_src`, and `xo_clk_src`; `disp_cc_milos_clk_regs_configure()` sets `DISP_CC_MISC_CMD` bit `0x10`.
- Dependencies/integration: uses the same Qualcomm clock framework pieces plus `qcom,milos-dispcc.h`; probe is the modern `qcom_cc_probe()` path with `driver_data`, `use_rpm = true`, two GDSCs, and reset mappings for core/core_int2/RSCC.
- Risks: the frequency tables contain non-integer-looking divisors in source form such as `1.5`, so understanding the `F()` macro expansion matters before reasoning about exact hardware programming; there is no local PLL configure call, so initialization behavior relies on the `alpha_plls` path in `qcom_cc_driver_data`.
- Study notes: compared with Kaanapali, this file is a good minimal example of the same framework pattern: one PLL, one DP path, one DSI path, explicit sleep/XO source clocks, and RSCC clocks exposed as first-class branches.

## `sources/bpf-next/drivers/clk/qcom/dispcc-qcm2290.c`
- Purpose: older-style DISP_CC driver for QCM2290, exposing a compact DSI-oriented display clock controller with one GDSC and one reset.
- Important symbols/configuration: one default alpha PLL (`disp_cc_pll0`) using `spark_vco`; parents are described by `fw_name` strings instead of DT index slots; RCGs exist for `mdss_byte0`, `mdss_ahb`, `mdss_esc0`, `mdss_mdp`, `mdss_pclk0`, `mdss_vsync`, and `sleep_clk_src`; probe manually configures the PLL, enables an always-on XO branch at register `0x604c`, then calls `qcom_cc_really_probe()`.
- Dependencies/integration: depends on the common Qualcomm clock helpers and the DT binding `qcom,dispcc-qcm2290.h`; unlike newer files, it uses `qcom_cc_map()` plus manual setup rather than the higher-level `qcom_cc_probe()` or `driver_data`.
- Risks: the visible software model does not register an XO clock object even though probe force-enables the hardware XO branch, so software-visible clocks are not the whole always-on story; the PLL struct itself does not carry `.config`, making the probe-time configure call essential.
- Study notes: this file is useful for understanding the older Qualcomm CC bring-up sequence: map registers, configure PLL explicitly, force required branch enables, then register clocks/domains/resets.

## `sources/bpf-next/drivers/clk/qcom/dispcc-qcs615.c`
- Purpose: DISP_CC driver for QCS615 with one PLL, one DP path, DSI byte/pixel support, rotation clocks, and RSCC clocks.
- Important symbols/configuration: `disp_cc_pll0` uses default alpha PLL registers with `clk_alpha_pll_slew_ops`; parent maps cover TCXO, GPLL0, one DP PHY link/div clock, and two DSI DSICLK sources; notable RCGs are `mdss_dp_{aux,crypto,link,pixel,pixel1}`, `mdss_mdp`, `mdss_rot`, `mdss_pclk0`, `mdss_vsync`, and `mdss_byte0`; the only critical CBCR listed is XO at `0x6054`.
- Dependencies/integration: uses `qcom_cc_probe()` with `driver_data` to register the PLL list and critical clocks; integrates with one `mdss_core_gdsc`; no reset table is declared in the visible file.
- Risks: many clocks derive from external PHY outputs, so successful runtime use depends on those providers and their DT wiring being correct; several frequency tables reuse the same parent selector and divider fields across different nominal rates, so rate interpretation should be confirmed against common-clock helper behavior.
- Study notes: this file shows a mid-generation pattern: descriptor-driven probe like the newer drivers, but simpler than Kaanapali and without extra sleep-source or register-configuration callbacks.

## `sources/bpf-next/drivers/clk/qcom/dispcc-sc7180.c`
- Purpose: SC7180 DISP_CC driver with one FABIA PLL, one exposed post-divider output, and a mixed DSI/DP display clock tree.
- Important symbols/configuration: `disp_cc_pll0` plus `disp_cc_pll0_out_even`; RCGs cover `mdss_ahb`, `byte0`, `dp_{aux,crypto,link,pixel}`, `esc0`, `mdp`, `pclk0`, `rot`, and `vsync`; probe builds a temporary `alpha_pll_config` for a 1380 MHz PLL setup and applies it via `clk_fabia_pll_configure()`.
- Dependencies/integration: integrates through `qcom_cc_map()` and `qcom_cc_really_probe()` rather than `qcom_cc_probe()`; uses DT-parent `fw_name` bindings from `qcom,dispcc-sc7180.h`; exposes one GDSC and two resets.
- Risks: the “out_even” post-divider name is hardware terminology, not an obvious divide-by-2 guarantee in this file alone, since the divider table only exposes `{0x0, 1}`; branch halt modes mix `BRANCH_HALT`, `BRANCH_VOTED`, and divider ops variants, so power/enable behavior is not uniform across branches.
- Study notes: this is a clean example of manual PLL bring-up with a derived post-divider clock later reused as an RCG parent.

## `sources/bpf-next/drivers/clk/qcom/dispcc-sc7280.c`
- Purpose: SC7280 DISP_CC driver extending the SC7180-style design with both DP and eDP clock paths plus a standalone sleep branch.
- Important symbols/configuration: one `LUCID` PLL (`disp_cc_pll0`) configured in probe; RCGs exist for `mdss_dp_*`, `mdss_edp_*`, `mdss_ahb`, `byte0`, `esc0`, `mdp`, `pclk0`, `rot`, and `vsync`; dividers include DP and eDP link dividers plus byte0 divider; probe keeps the XO branch alive via `qcom_branch_set_clk_en(regmap, 0x5008)`.
- Dependencies/integration: uses the manual `qcom_cc_map()`/`clk_lucid_pll_configure()`/`qcom_cc_really_probe()` flow; integrates one GDSC and two resets through `qcom,dispcc-sc7280.h`.
- Risks: the registered sleep clock is a branch without a visible source clock object, so not every hardware clock source is modeled symmetrically; GPLL parent names differ slightly from some other files (`gcc_disp_gpll0_clk`), which makes DT/provider-name matching important.
- Study notes: compared with SC7180, the key architectural expansion is parallel DP and eDP pipelines while retaining the same manual probe style and XO keepalive pattern.

## `sources/bpf-next/drivers/clk/qcom/dispcc-sc8280xp.c`
- Purpose: very large dual-instance DISP_CC driver for SC8280XP, supporting `dispcc0` and `dispcc1` through separate descriptors selected by OF match data.
- Important symbols/configuration: each instance has three PLLs (`PLL0`, `PLL1`, `PLL2`) plus a `PLL1_OUT_EVEN` post-divider; there are separate per-instance parent-data arrays because internal PLL parents differ by instance; the clock tree covers two DSI byte/pclk/esc paths, four DP TX blocks, MDP/ROT/VSYNC/RSCC paths, and sleep clocks; `clkr_to_alpha_clk_pll()` is used in probe to recover PLL objects from descriptor clock slots and configure them generically.
- Dependencies/integration: beyond the normal Qualcomm clock framework headers, probe uses `pm_runtime`, `pm_clock`, and `pm_clk_add()` because the controller depends on an interface clock before register access; integration is split into two `qcom_cc_desc` objects and two GDSC arrays, with shared reset definitions and a final always-on XO enable at `0x605c`.
- Risks: this file is highly duplication-prone because both instances reuse the same register offsets with different object graphs; correctness depends on the descriptor arrays keeping `DISP_CC_PLL0/1/2` mapped to actual `clk_alpha_pll` objects, or the container cast in probe becomes invalid; PM error paths matter because register access is gated by runtime PM state.
- Study notes: this is the clearest example in the set of descriptor-selected multi-instance clock controller support, with runtime PM wrapped around PLL configuration and registration rather than relying on `use_rpm` in `qcom_cc_desc`.
