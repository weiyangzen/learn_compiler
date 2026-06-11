## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8650.c`
- Purpose: Qualcomm SM8650 GPU clock-controller driver registering GPU PLLs, root generators, branch clocks, resets, and two GPU power domains (`gpu_cx_gdsc`, `gpu_gx_gdsc`).
- Important symbols: `gpu_cc_pll0`/`gpu_cc_pll1` use Lucid Ole PLLs with explicit `alpha_pll_config`; `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, and `gpu_cc_hub_clk_src` define the programmable sources; `gpu_cc_sm8650_clocks[]` is the exported clock table keyed by DT binding IDs.
- Dependencies: relies on Qualcomm common clock helpers (`qcom_cc_map`, `qcom_cc_really_probe`), alpha PLL helpers, branch/RCG/divider ops, GDSC support, and DT binding enums from `qcom,sm8650-gpucc.h` and reset bindings.
- Integration role: probe maps the register block, programs both PLLs with `clk_lucid_ole_pll_configure()`, then exposes the controller through the generic QCOM CC descriptor; downstream GPU, GMU, hub, and SMMU consumers get clocks/resets by binding index.
- Risks: correctness is register-layout-sensitive; several clocks are `CLK_SET_RATE_PARENT`, so consumer rate changes can propagate into shared upstream sources; GX GDSC embeds multiple reset lines and special power-on handling, so wrong flags would affect bring-up or collapse sequencing.
- Study notes: this file is a good template for newer QCOM GPUCC drivers using two PLLs plus `gdsc_gx_do_nothing_enable`; compare the clock table and reset map against later SoCs to see what blocks were added or removed.

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8750.c`
- Purpose: SM8750 GPUCC driver for a newer GPU clock block with one Taycan ELU PLL, one post-divider output, clock branches, resets, and a single CX GDSC.
- Important symbols: `gpu_cc_pll0` stores its config inline via `.config = &gpu_cc_pll0_config`; `gpu_cc_pll0_out_even` exposes a divided PLL output used by `gpu_cc_gmu_clk_src`; `gpu_cc_sm8750_driver_data` marks critical CBCR registers that must stay enabled.
- Dependencies: same QCOM clock framework pieces as other GPUCC drivers, plus runtime/RPM-aware probe path through `qcom_cc_probe()` and `use_rpm = true`.
- Integration role: `gpu_cc_sm8750_desc` supplies clocks, resets, GDSCs, RPM usage, and driver data so the common probe can configure PLLs and force-enable critical CBCRs without a custom per-clock probe sequence.
- Risks: only a subset of clocks is modeled compared with older GPUCC blocks; several always-on clocks are represented only as raw CBCR addresses in `gpu_cc_sm8750_critical_cbcrs[]`, so missing/incorrect addresses would silently break power management rather than DT-visible clock registration.
- Study notes: notable deltas from SM8650 are the simpler power-domain model, postdiv exposure as a registered clock, and use of common-driver data instead of manual `qcom_branch_set_clk_en()` calls in probe.

## `sources/bpf-next/drivers/clk/qcom/gpucc-x1e80100.c`
- Purpose: GPUCC driver for X1E80100 exposing GPU clocks, resets, XO/divider paths, and CX/GX GDSCs.
- Important symbols: mixed PLL topology with `gpu_cc_pll0` as Zonda Ole and `gpu_cc_pll1` as Lucid Ole; `gpu_cc_xo_clk_src`, `gpu_cc_demet_div_clk_src`, and `gpu_cc_xo_div_clk_src` model XO-derived infrastructure clocks in addition to GPU performance sources.
- Dependencies: Qualcomm common clock APIs, DT clock/reset IDs for `qcom,x1e80100-gpucc`, and GDSC helpers.
- Integration role: probe maps registers, programs both PLLs with SoC-specific helpers, force-enables `GPU_CC_CB_CLK` via `qcom_branch_set_clk_en()`, then registers the full descriptor.
- Risks: `gpu_cc_hub_clk_src` reuses `ftbl_gpu_cc_ff_clk_src`, which is fine only if hub and FF share the same valid rates; hard-coded always-enabled CB clock indicates unmodeled hardware dependency that consumers do not express through normal clock APIs.
- Study notes: compared with SM8650, this file exposes more XO-path plumbing and MND gfx3d clocks while still following the same “static clock objects + descriptor + small probe” pattern.

## `sources/bpf-next/drivers/clk/qcom/gpucc-x1p42100.c`
- Purpose: GPUCC driver for X1P42100, structurally close to X1E80100 but with runtime PM and slightly different clock/reset layout.
- Important symbols: two Lucid Ole PLLs (`gpu_cc_pll0`, `gpu_cc_pll1`), GMU/FF/HUB RCGs, many branch clocks, two GDSCs, and a reset table keyed by reused `x1e80100` clock binding header but local reset enums.
- Dependencies: adds `pm_runtime` handling around the usual QCOM clock framework; includes `common.h` for `qcom_branch_set_clk_en()` and mapping/probe helpers.
- Integration role: probe explicitly enables runtime PM, resumes the device, maps the block, programs both PLLs, manually keeps `GPU_CC_CB_CLK`, `GPU_CC_CXO_AON_CLK`, and `GPU_CC_DEMET_CLK` enabled, registers the controller, then drops the runtime PM reference.
- Risks: probe has a careful PM unwind on mapping failure but always calls `pm_runtime_put()` after `qcom_cc_really_probe()`, so later register access must come through framework-managed runtime PM; the reused `x1e80100` clock binding include suggests ABI compatibility pressure and is worth checking when adding IDs.
- Study notes: this is a good example of a clock controller whose register access requires explicit power-up before probing, unlike older always-accessible GPUCC blocks.

## `sources/bpf-next/drivers/clk/qcom/gxclkctl-kaanapali.c`
- Purpose: minimal driver for GX clock-control power-domain exposure on Kaanapali/Glymur/SM8750-class hardware.
- Important symbols: only `gx_clkctl_gx_gdsc` is modeled; `gx_clkctl_kaanapali_desc` has no clocks or resets, just GDSCs and `use_rpm = true`.
- Dependencies: depends on `common.h` QCOM CC helpers and `gdsc.h`; DT bindings supply the exported GDSC index.
- Integration role: `qcom_cc_probe()` registers a one-domain controller so other GPU pieces can reference the GX power domain even though this block does not publish clock nodes.
- Risks: extremely thin modeling means any future GXCLKCTL clocks or resets would require ABI expansion; correctness hinges entirely on the GDSC register layout and `gdsc_gx_do_nothing_enable` policy.
- Study notes: useful contrast against full GPUCC drivers: sometimes the QCOM CC framework is used purely as a power-domain wrapper.

## `sources/bpf-next/drivers/clk/qcom/hfpll.c`
- Purpose: generic HFPLL platform driver registering one regmap-backed PLL clock per compatible and exporting it via OF clock provider.
- Important symbols: `struct hfpll_data` instances (`qcs404`, `msm8976_a53`, `msm8976_a72`, `msm8976_cci`) capture register offsets, default values, VCO constraints, and lock bit; `qcom_hfpll_probe()` builds a `clk_hfpll` object dynamically.
- Dependencies: uses `clk-hfpll.h` for hardware ops/data layout, `devm_regmap_init_mmio()`, `devm_clk_register_regmap()`, and OF match data to select PLL characteristics.
- Integration role: each DT node supplies `clock-output-names`; the driver maps a small MMIO block, binds the compatible-specific `hfpll_data`, registers the clock, and adds a single-hw provider to the device tree.
- Risks: this driver assumes one parent at index 0 and no explicit parent-name lookup beyond that; the “firmware remains responsible” comment explains why `CLK_IGNORE_UNUSED` is used, so Linux will not gate a clock that may already be critical for CPU operation.
- Study notes: unlike the SoC-specific CC drivers, this file is a reusable primitive clock driver, not a controller with indexed clock tables or reset maps.

## `sources/bpf-next/drivers/clk/qcom/ipq-cmn-pll.c`
- Purpose: common PLL driver for multiple IPQ networking SoCs, modeling a single configurable CMN PLL plus multiple fixed-rate output clocks used by Ethernet, PPE/NSS, GCC, and PCS.
- Important symbols: `ipq*_output_clks[]` arrays encode SoC-specific fixed outputs; `clk_cmn_pll_set_rate()` programs hardware reference-clock selection, optional divider handling for 96 MHz, lock detect, reset, and poll-for-lock; `CMN_PLL_CLK` is additionally exposed in the onecell provider.
- Dependencies: requires runtime PM and PM clocks (`ahb`, `sys`) to access registers; uses regmap MMIO, generic `clk_hw_register_fixed_rate_parent_hw()`, and DT match data for the output clock list.
- Integration role: probe powers the block, registers the programmable parent PLL clock, registers fixed-rate child clocks by binding ID, and exports them as a onecell provider. DT is expected to assign the CMN PLL itself to 12 GHz via `assigned-clock-rates-u64`.
- Risks: rate programming validates only parent input frequencies, not requested CMN PLL output rates, because outputs are fixed by hardware; the 96 MHz special case writes two registers and is easy to regress; cleanup of fixed clocks is manual in failure/remove paths.
- Study notes: this file mixes generic clock-framework concepts with hardware bring-up sequencing more explicitly than the QCOM CC descriptor-based drivers, making it a strong reference for nonstandard fixed-output PLL blocks.

## `sources/bpf-next/drivers/clk/qcom/kpss-xcc.c`
- Purpose: small driver exposing a KPSS auxiliary mux clock for Krait-era systems.
- Important symbols: `aux_parents[]` names the two possible parents (`pll8_vote`, `pxo_board`), `aux_parent_map[]` maps them to raw mux values, and `kpss_xcc_driver_probe()` chooses register offset and output name based on compatible/match data.
- Dependencies: plain clk-provider APIs only; uses `devm_clk_hw_register_mux_parent_data_table()` rather than the QCOM CC framework.
- Integration role: for `qcom,kpss-acc-v1`, the output name comes from `clock-output-names` and register base is offset by `0x14`; for `qcom,kpss-gcc`, it hardcodes `acpu_l2_aux` and uses offset `0x28`. It then registers an OF clock provider returning that mux.
- Risks: pointer-valued match `.data = (void *)1UL` is only a Boolean selector; the driver never removes the OF provider explicitly because it uses non-devm `of_clk_add_hw_provider()`, so lifetime assumptions rely on platform-driver/device teardown semantics.
- Study notes: this is a narrowly scoped mux-only driver and a useful precursor to the more elaborate Krait clock composition in `krait-cc.c`.

## `sources/bpf-next/drivers/clk/qcom/krait-cc.c`
- Purpose: builds the composite Krait CPU/L2 clock tree out of HFPLL dividers, secondary muxes, and primary muxes, then exposes per-CPU and L2 clocks to DT consumers.
- Important symbols: `krait_notifier_cb()` temporarily switches muxes to a safe parent during HFPLL rate changes; `krait_add_div()`, `krait_add_sec_mux()`, and `krait_add_pri_mux()` dynamically create the layered clock objects; `krait_add_clks()` assembles one chain per CPU or for L2.
- Dependencies: depends heavily on `clk-krait.h` custom clock ops/types, CPU topology macros (`for_each_possible_cpu`, `for_each_online_cpu`), and standard clk registration/notifier APIs.
- Integration role: probe creates a fixed-rate `qsb` safe source, optionally a shared `acpu_aux`, allocates up to four CPU clocks plus L2, enables them to pin refcounts, then deliberately toggles rates to force HFPLL/mux reinitialization and publish stable current rates before registering an OF provider.
- Risks: several helper functions use static parent-data arrays and then mutate their contents per instantiation; that pattern works only if registrations consume/copy the needed state as expected. Probe also forcefully sets rates to `aux_rate`, then `2`, then back, which is inherently hardware-specific and risky if clock ops change semantics.
- Study notes: this file is more procedural than descriptor-based QCOM CC drivers; the notifier-driven safe-parent switching is the key mechanism to understand before touching Krait rate change behavior.

## `sources/bpf-next/drivers/clk/qcom/lcc-ipq806x.c`
- Purpose: LPASS/LCC clock-controller driver for IPQ806x, mainly audio interface clocks plus PLL4 and a PCM reset.
- Important symbols: `pll4`/`pll4_config` define the primary audio PLL; `mi2s_osr_src`, `pcm_src`, `spdif_src`, and `ahbix_clk` are the main rate generators with large frequency tables; `lcc_ipq806x_clks[]` exports the binding ABI.
- Dependencies: classic QCOM CC framework with regmap, PLL/RCG/branch/divider/mux helpers, and `qcom,lcc-ipq806x.h` binding IDs.
- Integration role: probe maps the block, configures PLL4 only if the bootloader has not already enabled it (`reg 0x0` zero check), writes `0xc4 = 0x1` to select PLL4 on the LPASS primary PLL mux, then registers clocks/resets.
- Risks: many audio rates rely on exact M/N and pre-divider programming; the bootloader-detection heuristic is minimal; direct magic write to `0xc4` is undocumented here and must match hardware expectations.
- Study notes: this file shows the older `struct clk_rcg` style with explicit `ns/md/mn/p/s` fields rather than the newer `clk_rcg2` used on recent SoCs.

## `sources/bpf-next/drivers/clk/qcom/lcc-msm8960.c`
- Purpose: LPASS/LCC clock-controller driver for MSM8960/APQ8064/MDM9615 audio clocks, with a larger set of I2S-style interfaces than the IPQ variant.
- Important symbols: macro families `CLK_AIF_OSR_*` generate repetitive OSR/div/bit clock objects for multiple interfaces; dual frequency tables (`*_492` and `*_393`) support two PLL4 speed plans selected at runtime by reading register `0x4`.
- Dependencies: QCOM CC framework, classic `clk_rcg`, branch/divider/mux helpers, and DT compatibility checks to patch PXO versus CXO naming for MDM9615.
- Integration role: probe optionally rewrites parent names for `qcom,lcc-mdm9615`, maps registers, selects the appropriate frequency tables based on PLL4 L value, forces PLL4 as LPASS primary PLL source with `regmap_write(0xc4, 0x1)`, then registers clocks.
- Risks: multiple global static tables are mutated during probe, so the driver assumes only one relevant instantiation or identical requirements across instances; macro-generated clocks reduce boilerplate but make per-clock register auditing harder.
- Study notes: this file is a good example of runtime frequency-plan switching in an older Qualcomm audio CC block.

## `sources/bpf-next/drivers/clk/qcom/lpass-gfm-sm8250.c`
- Purpose: glitch-free mux driver for SM8250 LPASS AONCC/AUDIOCC, exposing several parent-selectable codec master-clock/NPL muxes.
- Important symbols: `struct clk_gfm` wraps a simple bit-controlled mux register; `clk_gfm_get_parent()`/`clk_gfm_set_parent()` operate directly on MMIO; `aoncc_data` and `audiocc_data` select which mux objects and onecell table belong to each compatible.
- Dependencies: uses plain clk-provider APIs plus runtime PM/PM clocks to keep LPASS core clocks on while accessing the mux registers; no QCOM CC descriptor framework here.
- Integration role: probe picks the match-specific mux set, maps the register region, enables runtime PM and PM clocks from DT (`of_pm_clk_add_clks()`), patches each `clk_gfm` instance with the mapped base plus its offset, registers the mux clocks, and publishes a onecell provider.
- Risks: all muxes are 1-bit selectors but several instances share the same `mux_reg`; correctness depends on each consumer treating the output as a simple two-parent mux. The direct readl/writel path has no locking, so concurrent parent changes would serialize only via the clk framework.
- Study notes: this is a thin mux driver sitting on top of already-defined parent clocks, unlike the larger CC drivers that synthesize those parents locally.

## `sources/bpf-next/drivers/clk/qcom/lpassaudiocc-sc7280.c`
- Purpose: combined LPASS audio CC, AON CC, reset, and limited LPASS CC support for SC7280/QCM6490, with separate platform drivers in one file.
- Important symbols: two PLL domains are modeled (`lpass_audio_cc_pll` as Zonda, `lpass_aon_cc_pll` as Lucid), with many derived RCG/divider/branch clocks for external MCLK, RX/TX MCLK, codec memory, and audio HM. `lpass_audio_cc_reset_sc7280_desc` exposes soundwire resets separately.
- Dependencies: heavy use of QCOM clock framework, runtime PM, PM clocks, alpha PLL helpers, GDSCs, reset maps, and multiple DT binding headers.
- Integration role: `lpass_audio_cc_sc7280_probe()` either registers only resets for `qcm6490-lpassaudiocc` via `qcom_cc_probe_by_index()` or powers up, maps, programs the audio PLL, writes extra PLL-setting registers (`0x4`, `0x8`), registers audio clocks, then separately registers reset resources from MMIO index 1. `lpass_aon_cc_sc7280_probe()` similarly handles either a special ADSP PIL mode path or full AON PLL/clock registration.
- Risks: `lpass_audio_cc_sc7280_regmap_config` is a mutable global reused by both drivers and several probe paths; that is common in older QCOM drivers but sensitive to multiple instances. The ADSP PIL mode branch swaps from an AON-only descriptor to `lpass_cc_sc7280_desc`, so binding choice and DT properties materially change what resources are registered.
- Study notes: this is one of the denser files in the set and worth reading alongside the binding docs because multiple logical controllers share code, register config, and PM setup.

## `sources/bpf-next/drivers/clk/qcom/lpasscc-sc7280.c`
- Purpose: simple LPASS CC driver for SC7280 top-level and QDSP6SS clocks, split across two MMIO regions.
- Important symbols: only four branch clocks are modeled (`lpass_top_cc_lpi_q6_axim_hs_clk`, `lpass_qdsp6ss_core_clk`, `lpass_qdsp6ss_xo_clk`, `lpass_qdsp6ss_sleep_clk`); `lpass_cc_top_sc7280_desc` and `lpass_qdsp6ss_sc7280_desc` are registered from separate resource indices.
- Dependencies: uses `qcom_cc_probe_by_index()` rather than manual regmap mapping, plus runtime PM and PM clocks (`iface`) to access the device.
- Integration role: probe powers the block, optionally registers the QDSP6SS clock region when not in `qcom,adsp-pil-mode`, then always registers the top-CC region. `subsys_initcall()` makes the driver available early.
- Risks: `lpass_regmap_config` is reused and mutated between the first and second region registration; the QDSP halt bits are marked `BRANCH_HALT_SKIP`, so software will not validate those gates toggling, which can hide integration mistakes.
- Study notes: this file is intentionally small and mostly a region-splitting wrapper around the generic QCOM CC infrastructure.

## `sources/bpf-next/drivers/clk/qcom/lpasscc-sc8280xp.c`
- Purpose: reset-only LPASSCC/LPASSAUDIOCC driver for SC8280XP.
- Important symbols: two reset maps (`lpass_audiocc_sc8280xp_resets[]`, `lpasscc_sc8280xp_resets[]`) and two matching `qcom_cc_desc` objects; the match table picks the correct descriptor by compatible.
- Dependencies: only `common.h`/`reset.h` QCOM reset plumbing plus `qcom_cc_probe_by_index()`.
- Integration role: probe does no custom setup; it just selects the match data and registers reset controls from MMIO index 0.
- Risks: no clocks or GDSCs are modeled, so consumers must not expect this node to provide anything but resets; correctness is entirely in register offsets and bit positions.
- Study notes: a clean example of the minimum viable QCOM CC driver when the hardware interface needed by Linux is only reset control.

## `sources/bpf-next/drivers/clk/qcom/lpasscc-sdm845.c`
- Purpose: LPASS CC driver for SDM845 covering both AON-style LPASS CC branches and QDSP6SS branches across two MMIO regions.
- Important symbols: branch clocks only; `lpass_cc_sdm845_desc` serves the CC region and `lpass_qdsp6ss_sdm845_desc` serves the QDSP region.
- Dependencies: uses `qcom_cc_probe_by_index()` twice; no runtime PM logic in this file.
- Integration role: probe first registers region 0 as `"cc"` containing `lpass_q6ss_ahbm_aon_clk` and `lpass_q6ss_ahbs_aon_clk`, then region 1 as `"qdsp6ss"` with XO/sleep/core clocks.
- Risks: similar to SC7280, QDSP6SS halt status is skipped because reset state prevents reliable readback; any later extension must preserve the region index ABI.
- Study notes: this is the SDM845-era counterpart to `lpasscc-sc7280.c`, but even more minimal.

## `sources/bpf-next/drivers/clk/qcom/lpasscc-sm6115.c`
- Purpose: reset-only LPASSCC/LPASSAUDIOCC driver for SM6115.
- Important symbols: each reset entry includes a `udelay = 500`, unlike some simpler reset maps; two separate descriptors are selected through OF match data.
- Dependencies: QCOM reset framework via `common.h`/`reset.h`; probe uses `qcom_cc_probe_by_index()`.
- Integration role: either `qcom,sm6115-lpassaudiocc` or `qcom,sm6115-lpasscc` causes registration of one reset controller from resource index 0.
- Risks: again, only resets are modeled. The explicit microsecond delay after reset toggles implies hardware timing sensitivity that callers depend on.
- Study notes: compare with `lpasscc-sc8280xp.c` to see how Qualcomm reset maps evolve to include per-reset delays.

## `sources/bpf-next/drivers/clk/qcom/lpasscorecc-sc7180.c`
- Purpose: LPASS core clock-controller and HM GDSC support for SC7180, with separate drivers for the core clock region and HM region.
- Important symbols: `lpass_lpaaudio_dig_pll` is a Fabia PLL with a local `clk_alpha_pll_regs_offset` table; `core_clk_src`, `ext_mclk0_clk_src`, `lpaif_pri_clk_src`, and `lpaif_sec_clk_src` drive key audio data paths; three GDSCs model core/audio/PDC HM domains.
- Dependencies: QCOM CC framework, alpha PLL helpers, runtime PM with PM clocks, and GDSC support.
- Integration role: `lpass_core_cc_sc7180_probe()` powers the device, first registers audio HM GDSCs from region index 1, then maps the core CC region, force-enables a SYSNOC sway clock via raw CBCR address `0x24000`, writes two PLL-related registers before `clk_fabia_pll_configure()`, and finally registers clocks. `lpass_hm_core_probe()` separately registers the HM-core GDSC region from index 0.
- Risks: mutable global regmap config is shared across both drivers; direct register writes around PLL setup are undocumented locally and easy to miss in refactors; the always-on branch enable indicates a hardware dependency not expressed through a modeled clock.
- Study notes: this file is a bridge between the older simple LPASS CC drivers and the more feature-rich SC7280 LPASS audio/core controllers.

## `sources/bpf-next/drivers/clk/qcom/lpasscorecc-sc7280.c`
- Purpose: LPASS core clock-controller and HM GDSC driver for SC7280.
- Important symbols: `lpass_core_cc_dig_pll` is a Lucid PLL with odd and main-divided outputs; `lpass_core_cc_core_clk_src` provides several core operating points up to 204.8 MHz; external IF and MCLK RCGs share a standard audio-rate table; `lpass_core_cc_lpass_core_hm_gdsc` exposes the HM domain.
- Dependencies: QCOM CC framework, Lucid PLL/postdiv helpers, RCG2/divider/branch helpers, and GDSC support.
- Integration role: the main probe maps/registers the core CC block, configures the PLL, and registers clocks; the separate HM probe registers the GDSC-only region by resource index 0. Both are started from `subsys_initcall()`.
- Risks: as in sibling drivers, a mutable global `lpass_core_cc_sc7280_regmap_config` is reused across probes. Only the odd PLL postdiv is exported directly; other rates depend on a read-only divider from the main output, so register definitions must stay aligned with hardware revisions.
- Study notes: compare with `lpasscorecc-sc7180.c` to see the transition from Fabia to Lucid PLLs and from separate audio/core HM handling to a slightly simpler clock set.
