## `sources/bpf-next/drivers/clk/qcom/gpucc-milos.c`
- Purpose: GPU clock controller driver for `qcom,milos-gpucc`; registers clocks, one CX power domain, resets, and critical always-on CBCRs via the common Qualcomm CC framework.
- Important symbols/config: `gpu_cc_pll0` uses a LUCID_OLE alpha PLL with an explicit 700 MHz config and exported `gpu_cc_pll0_out_even` post-divider; `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, and `gpu_cc_hub_clk_src` define the main programmable sources; `gpu_cc_milos_driver_data` adds `alpha_plls` and `clk_cbcrs`.
- Dependencies: relies on `dt-bindings/clock/qcom,milos-gpucc.h`, Qualcomm clock primitives (`clk-alpha-pll`, `clk-branch`, `clk-rcg`, divider helpers), `gdsc`, `reset`, and `common.h`/`qcom_cc_probe`.
- Integration role: `gpu_cc_milos_desc` is the exported topology for DT consumers; `use_rpm = true` and the `GPU_CC_CX_GDSC` definition show this block participates in RPM-mediated power/clock control.
- Risks/study notes: clock ID ordering is explicitly tied to DT binding order; several critical clocks are not modelled as regular `clk_regmap` entries and are only preserved through raw CBCR addresses, so ABI/review work should track both `clks[]` and `critical_cbcrs[]`.

## `sources/bpf-next/drivers/clk/qcom/gpucc-msm8998.c`
- Purpose: GPUCC driver for `qcom,msm8998-gpucc`, modelling a simpler pre-RCG-heavy block with one PLL, branch clocks, resets, and CX/GX GDSCs.
- Important symbols/config: `gpupll0` is FABIA-based, with `gpupll0_out_even` as the only exposed post-divided output; `gfx3d_clk_src` is fed only from `gpupll0_out_even`; `gpu_gx_gdsc` includes reset/cxcs metadata for GX bring-up.
- Dependencies: uses Qualcomm common clock helpers plus `regmap_write_bits()` in probe for silicon-specific tweaks after `qcom_cc_map()`.
- Integration role: probe performs two direct register writes before `qcom_cc_really_probe()` to keep peripheral logic on and adjust droop detector behavior, so this file is not purely declarative clock data.
- Risks/study notes: the direct writes target `gfx3d_clk.clkr.enable_reg` (`0x1098`) and overload that register for non-enable tuning bits; when auditing bring-up failures, include these side effects, not just the clock tree.

## `sources/bpf-next/drivers/clk/qcom/gpucc-qcm2290.c`
- Purpose: GPUCC driver for low-end `qcom,qcm2290-gpucc` with runtime-PM-managed probe, one PLL, GX/CX power domains, and a small branch/RCG set.
- Important symbols/config: `gpu_cc_pll0` is a HUAYRA_2290 PLL configured in probe; `gpu_cc_gx_gfx3d_clk_src` carries the performance table up to `1123200000`; `gpu_cx_gdsc`/`gpu_gx_gdsc` describe the two power domains.
- Dependencies: adds PM dependencies absent in many peers: `pm_runtime`, `pm_clock`, `devm_pm_clk_create()`, and `pm_clk_add()` before clock programming.
- Integration role: probe powers the block, programs the PLL, forces `GPU_CC_GX_CXO_CLK` via `regmap_update_bits(regmap, 0x1060, BIT(0), BIT(0))`, then registers clocks with `qcom_cc_really_probe()`.
- Risks/study notes: error handling is weak: after `qcom_cc_really_probe()` failure, the function logs and still returns `0` after `pm_runtime_put_sync()`, so registration failures can be masked; the error text also says “display clock controller,” likely copied from another driver.

## `sources/bpf-next/drivers/clk/qcom/gpucc-qcs615.c`
- Purpose: GPUCC driver for `qcom,qcs615-gpucc`, featuring two PLLs plus explicit fixed-factor CRC divider clocks exposed through `clk_hws`.
- Important symbols/config: `gpu_cc_pll0`/`gpu_cc_pll1` use slew-capable default alpha PLLs; `crc_div_pll0`/`crc_div_pll1` model the Clock Ramp Controller divide-by-2 outputs; `clk_qcs615_regs_crc_configure()` applies CRC enable/bypass programming and GMU wake/sleep settings.
- Dependencies: standard Qualcomm clock framework plus `driver_data` hooks in `qcom_cc_driver_data` for `alpha_plls`, critical CBCRs, and custom register programming.
- Integration role: unlike many drivers, non-`clk_regmap` `clk_hw` objects are exported through `gpu_cc_qcs615_hws[]`; consumers can reference CRC-divided clocks even though they are not branch/regmap clocks.
- Risks/study notes: CRC programming is partly raw-register based (`0x1028`, `0x1024`), so matching silicon documentation matters; `gpu_cc_gx_gfx3d_clk` uses `BRANCH_HALT_SKIP`, which can hide halt-state visibility during debug.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sa8775p.c`
- Purpose: Shared GPUCC driver for `qcom,sa8775p-gpucc` and `qcom,qcs8300-gpucc`, with runtime mutation of clock tables/config depending on compatible.
- Important symbols/config: dual LUCID_EVO PLLs (`gpu_cc_pll0`, `gpu_cc_pll1`), shared FF/GMU/HUB/XO sources, and a large branch set; `gpu_cc_sa8775p_clocks[]` intentionally contains `NULL` entries for `GPU_CC_CX_ACCU_SHIFT_CLK` and `GPU_CC_GX_ACCU_SHIFT_CLK` unless the node is `qcs8300`.
- Dependencies: uses `of_device_is_compatible()` in probe to select alternate PLL0 rate and expose extra clocks.
- Integration role: probe patches data structures in place before PLL configuration and `qcom_cc_really_probe()`, so effective ABI depends on DT compatible, not just compiled code.
- Risks/study notes: consumers must tolerate variant-dependent clock availability; the mutable global `gpu_cc_pll0_config` and `gpu_cc_sa8775p_clocks[]` make review of probe ordering important.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sar2130p.c`
- Purpose: GPUCC driver for `qcom,sar2130p-gpucc`, with two LUCID_OLE PLLs, FF/GMU/HUB routing, and explicit reset bindings from both clock and reset DT headers.
- Important symbols/config: PLL0/PLL1 are configured for 470 MHz and 440 MHz base outputs; `gpu_cc_gmu_clk_src` allows TCXO plus two PLL-derived GMU rates; `gpu_gx_gdsc` carries three reset lines and a custom `power_on`.
- Dependencies: standard Qualcomm clock/GDSC/reset stack; probe uses `dev_err_probe()` on mapping failure and `qcom_branch_set_clk_en()` to force-enable a raw CBCR.
- Integration role: after PLL programming, probe keeps `GPU_CC_DEMET_CLK` always on via address `0x900c`, then registers the block.
- Risks/study notes: `gpu_cc_hub_clk_src` reuses `ftbl_gpu_cc_ff_clk_src` instead of its own frequency table, which may be intentional but is easy to overlook during rate-table audits.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sc7180.c`
- Purpose: Minimal GPUCC driver for `qcom,sc7180-gpucc`; mostly GMU/CXO/CX/GX support with a single FABIA PLL.
- Important symbols/config: `gpu_cc_pll1` is the only PLL and is configured in probe to 360 MHz; `gpu_cc_gmu_clk_src` supports only 19.2 MHz and 200 MHz; `cx_gdsc`/`gx_gdsc` are simple VOTABLE/CLAMP_IO domains.
- Dependencies: uses raw wake/sleep mask macros for `gpu_cc_cx_gmu_clk` rather than higher-level helper wrappers.
- Integration role: probe maps registers, configures PLL1, writes recommended GMU wake/sleep bits at `0x1098`, and hands the description to `qcom_cc_really_probe()`.
- Risks/study notes: there are no reset mappings here, so reset control must be elsewhere; the file is a good baseline for the smallest modern Qualcomm GPUCC driver shape.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sc7280.c`
- Purpose: GPUCC driver for `qcom,sc7280-gpucc`, extending the SC7180-style layout with two PLLs, HUB clocks/dividers, and extra MND1X clocks.
- Important symbols/config: `gpu_cc_pll1` has a fixed 500 MHz config programmed in probe; `gpu_cc_hub_clk_src` and its two read-only dividers feed AHB/CX-int branches; `gpu_cc_mnd1x_{0,1}_gfx3d_clk` are exposed as standalone branches.
- Dependencies: Qualcomm clock/GDSC/reset helpers plus raw `qcom_branch_set_clk_en()`/`regmap_update_bits()` in probe for always-on setup.
- Integration role: probe configures only PLL1, then forces `GPU_CC_CB_CLK` and `GPUCC_CX_GMU_CLK` on, and sets bit 13 in the GMU CBCR before registration.
- Risks/study notes: the GDSC array variable is named `gpu_cc_sc7180_gdscs[]` even though used by SC7280; harmless but easy to misread during grep-based audits.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sc8280xp.c`
- Purpose: GPUCC driver for `qcom,sc8280xp-gpucc`, similar to SC7280 but with two configured PLLs and explicit runtime PM around the whole probe flow.
- Important symbols/config: `gpu_cc_pll0`/`gpu_cc_pll1` use LUCID 5LPE configs; GMU and HUB RCGs mirror other high-end Qualcomm blocks; `gx_gdsc` adds `supply = "vdd-gfx"`.
- Dependencies: requires `pm_runtime`; probe powers the device before `qcom_cc_map()` and drops runtime PM after `qcom_cc_really_probe()`.
- Integration role: this file demonstrates a fully PM-gated registration path, with explicit always-on enables for `GPU_CC_CB_CLK` and `GPU_CC_CXO_CLK`.
- Risks/study notes: mapping failure path manually calls `pm_runtime_put()` before returning; when changing probe flow, preserve the current PM balance.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sdm660.c`
- Purpose: Older-style GPUCC driver shared by `qcom,gpucc-sdm660` and `qcom,gpucc-sdm630`, with two generic alpha PLLs and a custom `clk_rcg2_gfx3d` source.
- Important symbols/config: `gfx3d_clk_src` is a `clk_rcg2_gfx3d` object rather than a plain `clk_rcg2`; PLL0 and PLL1 are configured to 800 MHz and 740 MHz in probe; `gpu_gx_gdsc` includes `cxcs` linkage to the GX clock CBCR.
- Dependencies: uses legacy-style parent naming (`xo`, `gcc_gpu_gpll0_clk`) and a more manual PLL config struct assembly in probe.
- Integration role: clocks are exported through `gpucc_sdm660_clocks[]`, resets through `gpucc_sdm660_resets[]`, then registered with `qcom_cc_really_probe()`.
- Risks/study notes: because `clk_rcg2_gfx3d` bundles child HW pointers and a custom op set (`clk_gfx3d_ops`), later refactors should not treat it as interchangeable with the newer shared `clk_rcg2` paths.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sdm845.c`
- Purpose: Minimal SDM845 GPUCC driver with one FABIA PLL, GMU source/branch, CXO branch, and two power domains.
- Important symbols/config: `gpu_cc_pll1_config` is very small (`l`, `alpha` only); wake/sleep settings for `gpu_cc_cx_gmu_clk` are applied directly in probe using CBCR bitfield macros.
- Dependencies: no reset array is present; the block depends only on `clk-alpha-pll`, `clk-branch`, `clk-rcg`, `gdsc`, and `common`.
- Integration role: probe sequence is straightforward: map, configure PLL, program GMU wake/sleep policy, register description.
- Risks/study notes: this is another good baseline file for comparing how later SoCs expanded the same GMU/CXO/GDSC skeleton.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm4450.c`
- Purpose: Rich GPUCC driver for `qcom,sm4450-gpucc`, with dual PLLs, FF/GMU/GFX3D/HUB/XO routing, many branch clocks, resets, and CX/GX GDSCs.
- Important symbols/config: PLL0/PLL1 are LUCID_EVO at 680 MHz and 500 MHz; `gpu_cc_gx_gfx3d_clk_src` carries the GPU performance table to 1.01 GHz; multiple read-only dividers (`demet`, `hub_ahb`, `hub_cx_int`, `xo`) model hardware-generated ratios.
- Dependencies: depends on common Qualcomm CC helpers plus direct always-on CBCR enable in probe for CB, CXO_AON, and DEMET clocks.
- Integration role: exported arrays include a wide ABI surface for consumers through `dt-bindings/clock/qcom,sm4450-gpucc.h`; resets cover hub, FF, GMU, ACD, GX, and XO sub-blocks.
- Risks/study notes: parent maps list EVEN/ODD variants but parent data points both back to the same PLL `hw`; the selection semantics are encoded in mux values, so rate/debug work must inspect parent maps, not just `.hw` identities.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm6115.c`
- Purpose: GPUCC driver for `qcom,sm6115-gpucc`, using two default alpha PLLs plus exposed post-dividers (`pll0_out_aux2`, `pll1_out_aux`) to feed the 3D source.
- Important symbols/config: `gpu_cc_pll0` is 1200 MHz-capable and `gpu_cc_pll1` is 640 MHz-capable; `gpu_cc_gx_gfx3d_clk_src` uses AUX/AUX2 outputs for its frequency table up to 980 MHz; probe sets GMU wake/sleep and forces memory/peripheral bits on for `gpu_cc_gx_gfx3d_clk`.
- Dependencies: standard Qualcomm clock helpers plus convenience helpers `qcom_branch_set_wakeup()`, `qcom_branch_set_sleep()`, `qcom_branch_set_force_mem_core()`, and `qcom_branch_set_force_periph_on()`.
- Integration role: clocks, one reset, and two GDSCs are registered through `gpu_cc_sm6115_desc`.
- Risks/study notes: `gpu_cc_parent_data_0[]` and `gpu_cc_parent_data_1[]` use `.index = P_BI_TCXO` instead of the DT index constant, unlike most sibling files; this looks inconsistent and deserves scrutiny if parent lookup issues appear.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm6125.c`
- Purpose: GPUCC driver for `qcom,sm6125-gpucc`, structurally close to SM6115 but exposing PLL objects directly as AUX2 outputs rather than separate postdiv objects.
- Important symbols/config: `gpu_cc_pll0_out_aux2` and `gpu_cc_pll1_out_aux2` are `clk_alpha_pll` instances configured for 1020 MHz and 930 MHz and used directly as parents of `gpu_cc_gx_gfx3d_clk_src`; AHB clock is marked critical.
- Dependencies: common Qualcomm CC/GDSC stack; probe configures both PLLs and applies the same GMU wake/sleep plus force-mem/periph-on helpers as SM6115.
- Integration role: `gpu_cc_sm6125_clocks[]` exports a compact set focused on GX/CX control, without reset maps in the descriptor.
- Risks/study notes: parent data again uses `.index = P_BI_TCXO` rather than DT indices in some arrays; also, unlike SM6115, no reset description is supplied despite active GX/CX domains.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm6350.c`
- Purpose: GPUCC driver for `qcom,sm6350-gpucc` with two FABIA PLLs and an exposed fixed-factor CRC divider clock used as the main 3D source parent.
- Important symbols/config: `crc_div` is registered through `clk_hws[]`; PLL0/PLL1 are configured around 506/514 MHz; `gpu_cc_gx_gfx3d_clk_src` uses the CRC-divided path for all listed GPU rates.
- Dependencies: uses both `clk_hws` and `clk_regmap` arrays in `qcom_cc_desc`; probe manually programs GMU wake/sleep bits with local mask macros.
- Integration role: the driver exports a mid-generation Qualcomm GPUCC with ACD subclocks, CX/GX branches, and two GDSCs but no explicit reset table.
- Risks/study notes: the split between parent-map symbolic names (`P_CRC_DIV`, odd/even PLL outputs) and actual parent hardware objects is important for understanding available mux choices.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm6375.c`
- Purpose: GPUCC driver for `qcom,sm6375-gpucc`, with dual LUCID PLLs, GX/CX branch clocks, runtime PM in probe, and explicit SNOC DVM parent from DT.
- Important symbols/config: `gpucc_pll0`/`gpucc_pll1` are 532/514 MHz; `gpucc_cx_snoc_dvm_clk` takes its parent from `DT_GCC_GPU_SNOC_DVM_GFX_CLK` rather than an internal RCG; `gpu_gx_gdsc` carries three resets.
- Dependencies: uses runtime PM around mapping/probe; standard Qualcomm CC/GDSC/reset helpers handle the rest.
- Integration role: this file is partly declarative, partly integration glue for an externally provided SNOC DVM clock path.
- Risks/study notes: unlike several peers, probe does not apply extra wake/sleep or force-on tuning; if behavior diverges from sibling SoCs, that omission is one place to inspect.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8150.c`
- Purpose: GPUCC driver shared by `qcom,sm8150-gpucc` and `qcom,sc8180x-gpucc`, focused on GMU/CXO/APB/CX/GX support around a single TRION PLL.
- Important symbols/config: `gpu_cc_pll1` is the only PLL; `gpu_cc_gmu_clk_src` swaps between `ftbl_gpu_cc_gmu_clk_src` and `ftbl_gpu_cc_gmu_clk_src_sc8180x` depending on compatible.
- Dependencies: standard Qualcomm CC/GDSC/reset stack plus `of_device_is_compatible()` to patch the GMU frequency table before PLL configuration.
- Integration role: reset IDs include CX, GMU, GX, SPDM, and XO; two GDSCs model the power domains.
- Risks/study notes: the variant-specific frequency-table mutation is global, so probe ordering matters if this code were ever reused in multi-instance contexts.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8250.c`
- Purpose: GPUCC driver for `qcom,sm8250-gpucc`, structurally close to SM8150 but with HLOS1 vote clock exposure and different halt-check policies.
- Important symbols/config: `gpu_cc_pll1` is a LUCID PLL configured to 500 MHz-equivalent settings; `gpu_cc_cx_gmu_clk` wake/sleep policy is programmed directly in probe; reset map includes ACD, GFX3D_AON, GMU, GX, CX, and XO.
- Dependencies: plain Qualcomm CC helpers; no runtime PM or custom driver data.
- Integration role: `gpu_cc_sm8250_clocks[]` is intentionally narrow, exporting only management/always-on clocks rather than a full gfx3d source tree.
- Risks/study notes: lack of GFX3D source definitions means consumers of this block use a different interface split than later parts; avoid assuming uniform clock IDs across SoCs.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8350.c`
- Purpose: Larger SM8350 GPUCC driver with dual LUCID 5LPE PLLs, HUB divider tree, QDSS support clocks, MND1X outputs, resets, and GDSCs.
- Important symbols/config: `gpu_cc_pll0`/`gpu_cc_pll1` are both configured in probe; `gpu_cc_hub_clk_src` plus `hub_ahb_div`/`hub_cx_int_div` build the management side; QDSS clocks (`cx_qdss_*`, `gx_qdss_tsctr`) are explicit branches.
- Dependencies: uses a shared parent-data object for TCXO and the usual Qualcomm helpers.
- Integration role: compared with leaner drivers, this one exports much more debug/instrumentation-related ABI through the clock table.
- Risks/study notes: probe only configures PLLs and registers the block, with no extra always-on tweaks; if silicon requires them, they are not visible here.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8450.c`
- Purpose: Shared GPUCC driver for `qcom,sm8450-gpucc` and `qcom,sm8475-gpucc`, with variant-specific PLL implementation/config selection at probe time.
- Important symbols/config: base path uses LUCID_EVO PLLs; SM8475 path switches both PLLs to LUCID_OLE register layouts and separate config structs before calling `clk_lucid_ole_pll_configure()`. FF, GMU, HUB, XO, divider, and many GX/CX branches are described.
- Dependencies: standard Qualcomm helpers plus `of_device_is_compatible()` to mutate PLL register tables and choose configuration functions.
- Integration role: `gpu_cc_sm8450_clocks[]` exports a broad ABI surface including FF, DEMET, frequency measurement, MND1X, and HUB clocks; resets also cover GX ACD IROOT.
- Risks/study notes: variant handling mutates global PLL objects in probe; reviewers should verify all later consumers see the intended `regs` table and that no mixed-function path uses the wrong PLL ops/config.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8550.c`
- Purpose: GPUCC driver for `qcom,sm8550-gpucc`, using dual LUCID_OLE PLLs and a management-focused clock tree with FF/GMU/HUB/XO/divider branches.
- Important symbols/config: `gpu_cc_pll0`/`gpu_cc_pll1` are configured via `clk_lucid_ole_pll_configure()`; GMU supports 19.2/220/550 MHz; `gpu_cc_sm8550_clocks[]` exposes DEMET/XO/HUB/measurement clocks but no explicit GX GFX3D source.
- Dependencies: standard Qualcomm clock/GDSC/reset helpers; probe force-enables `GPU_CC_CXO_AON_CLK` and `GPU_CC_DEMET_CLK`.
- Integration role: two GDSCs with `RETAIN_FF_ENABLE` model retained state across power transitions; reset map covers ACD, FF, GMU, GX, CX, FAST_HUB, and XO.
- Risks/study notes: as with some recent parts, important always-on behavior is split between modelled clocks and raw CBCR forcing in probe, so functional analysis should include both.
