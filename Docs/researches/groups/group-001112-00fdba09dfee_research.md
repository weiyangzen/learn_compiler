## `sources/bpf-next/drivers/clk/mediatek/clk-mtk.c`
- Purpose: shared MediaTek clock-provider glue for allocating `clk_hw_onecell_data`, registering fixed/factor/composite/divider/gate/mux clocks, wiring OF providers, runtime PM, and optional reset-controller setup.
- Important symbols: `cg_regs_dummy` and `mtk_clk_dummy_ops` support placeholder clocks; `mtk_alloc_clk_data()`/`mtk_devm_alloc_clk_data()` initialize every slot to `ERR_PTR(-ENOENT)`; `__mtk_clk_simple_probe()` is the main orchestration path driven by `struct mtk_clk_desc`.
- Dependencies: Linux CCF APIs (`clk_hw_register_*`, `of_clk_add_hw_provider`), MediaTek mux/gate helpers from `clk-mux.h`/`clk-gate.h`, OF I/O mapping, runtime PM, and reset registration via `mtk_register_reset_controller_with_dev()`.
- Integration role: platform-specific MediaTek drivers populate `mtk_clk_desc`; this file turns those tables into a full provider, including shared-I/O handling and optional notifier/reset hooks.
- Risks: composite registration unwind has a likely bug, checking `clk_data->hws[mcs->id]` instead of `mc->id` inside the error loop; `num_clks` assumes IDs fit the summed count, so sparse/non-dense IDs would break indexing.
- Study notes: read this first to understand MediaTek probe/remove lifetime and the expected descriptor contract before diving into per-SoC tables.

## `sources/bpf-next/drivers/clk/mediatek/clk-mtk.h`
- Purpose: public descriptor/header layer for MediaTek common clock drivers.
- Important symbols: `CLK_DUMMY` and `GATE_DUMMY`; table structs `mtk_fixed_clk`, `mtk_fixed_factor`, `mtk_composite`, `mtk_clk_divider`, `mtk_clk_desc`; convenience macros such as `FIXED_CLK`, `FACTOR`, `MUX_GATE`, `MUX_DIV_GATE`, `DIV_GATE`.
- Dependencies: Linux CCF core types, spinlocks, MMIO types, and MediaTek reset support via `reset.h`.
- Integration role: platform clock drivers declare static tables with these structs/macros, then pass them into the common probe path from `clk-mtk.c`.
- Risks: many macros encode sentinel values like `-1` for absent mux/gate/divider pieces; misuse silently changes composite behavior. `mtk_clk_desc` assumes callers supply matching counts, locks, and optional PM/reset hooks consistently.
- Study notes: this header defines the data model; the meaning of each field becomes concrete in `clk-mtk.c`, `clk-mux.c`, and SoC-specific table files.

## `sources/bpf-next/drivers/clk/mediatek/clk-mux.c`
- Purpose: MediaTek-specific mux/gate clock implementation on top of `regmap`, including fenced enable flows, hardware-voter support, and PLL-rate-change notifier support.
- Important symbols: `struct mtk_clk_mux`; ops tables `mtk_mux_clr_set_upd_ops`, `mtk_mux_gate_clr_set_upd_ops`, `mtk_mux_gate_fenc_clr_set_upd_ops`, `mtk_mux_gate_hwv_fenc_clr_set_upd_ops`; notifier path `devm_mtk_clk_mux_notifier_register()`.
- Dependencies: `regmap`, `device_node_to_regmap()`, `mtk_clk_get_hwv_regmap()`, Linux mux helpers like `clk_mux_determine_rate_flags()`, and MediaTek mux descriptors from `clk-mux.h`.
- Integration role: `mtk_clk_register_muxes()` converts `struct mtk_mux` tables into registered clocks and stores them in `clk_hw_onecell_data`; optional hardware-voter regmap is fetched from DT.
- Risks: `mtk_clk_register_mux()` allocates `clk_mux` before verifying required HWV regmap, then returns `dev_err_ptr_probe()` without freeing it; that is a visible leak path. Reparent bookkeeping is subtle: update bits are only asserted on value change, with deferred application when a disabled clock is later enabled.
- Study notes: fenced/HWV paths are the interesting hardware-specific behavior; compare enable/disable and `set_parent` paths to understand when status polling is against the main regmap vs hardware-voter regmap.

## `sources/bpf-next/drivers/clk/mediatek/clk-mux.h`
- Purpose: descriptor/macros for MediaTek mux/gate clocks and notifier data.
- Important symbols: `struct mtk_mux` captures register offsets, mux/gate/update/fence bits, optional parent remap table, and chosen `clk_ops`; `struct mtk_mux_nb` stores notifier state (`bypass_index`, `original_index`).
- Dependencies: Linux notifier/clock types and the ops exported by `clk-mux.c`.
- Integration role: SoC drivers instantiate mux tables with macros like `MUX_GATE_CLR_SET_UPD`, `MUX_GATE_FENC_CLR_SET_UPD`, and `MUX_GATE_HWV_FENC_CLR_SET_UPD`; common registration code consumes them.
- Risks: macros derive `num_parents` from array size, so mismatched `parent_index` arrays or unusual hardware encodings can corrupt parent selection semantics. Several macros hardwire ops variants, so choosing the wrong macro changes enable/status/register behavior.
- Study notes: the macro family maps directly to the ops tables in `clk-mux.c`; this is the quickest way to decode a platform mux entry.

## `sources/bpf-next/drivers/clk/mediatek/clk-pll.c`
- Purpose: MediaTek PLL implementation: rate calculation, prepare/unprepare sequencing, optional tuner control, and bulk registration/unregistration.
- Important symbols: rate helpers `__mtk_pll_recalc_rate()`, `mtk_pll_calc_values()`, `mtk_pll_set_rate_regs()`; ops tables `mtk_pll_ops` and `mtk_pll_fenc_clr_set_ops`; registration helpers `mtk_clk_register_pll*()`.
- Dependencies: raw MMIO via `readl`/`writel`, delay helpers, `struct mtk_pll_data` from `clk-pll.h`, and Linux CCF PLL callbacks.
- Integration role: per-SoC tables describe register layout and limits; this file builds a `clk_hw` around that layout and exposes standard CCF rate/prepare behavior.
- Risks: `mtk_clk_register_plls()` maps one base with `of_iomap()` and only unmaps on error or bulk-unregister, so lifetime is intentionally tied to clock objects rather than device-managed resources. Rate math depends on correct `pcwbits`, `pcwibits`, `div_table`, and post-divider encoding; descriptor mistakes become silent frequency errors.
- Study notes: `mtk_pll_calc_values()` and `__mtk_pll_recalc_rate()` are the core math; `mtk_pll_prepare()` shows the required power/iso/reset/tuner ordering for these PLLs.

## `sources/bpf-next/drivers/clk/mediatek/clk-pll.h`
- Purpose: MediaTek PLL descriptor and object definitions.
- Important symbols: `struct mtk_pll_data` describes register offsets, bit fields, limits, flags, optional custom ops, and parent; `struct mtk_clk_pll` stores resolved MMIO pointers and runtime state; flags include `HAVE_RST_BAR`, `PLL_AO`, `PLL_PARENT_EN`.
- Dependencies: Linux CCF types and MMIO pointer types.
- Integration role: SoC drivers fill `mtk_pll_data` tables; `clk-pll.c` consumes them to create CCF PLLs.
- Risks: many fields are optional with fallback behavior (`en_reg`, `pcw_chg_reg`, default `pll_en_bit`, default integer bits), so partial descriptors can still register but behave differently than intended.
- Study notes: this header is the contract for all MediaTek PLL table files; pair it with `mtk_clk_register_pll_ops()` to see how each field is interpreted.

## `sources/bpf-next/drivers/clk/mediatek/clk-pllfh.c`
- Purpose: extends MediaTek PLL support with FHCTL/frequency-hopping-backed rate changes when DT enables it.
- Important symbols: `to_mtk_fh()`, `mtk_fhctl_set_rate()`, `fhctl_parse_dt()`, `pllfh_init()`, `mtk_clk_register_pllfhs()`, `mtk_clk_unregister_pllfhs()`.
- Dependencies: base PLL logic from `clk-pll.*`, FHCTL helpers from `clk-fhctl.h`, DT parsing of compatible node plus `clocks` and `mediatek,hopping-ssc-percent` properties.
- Integration role: at registration time each PLL either uses plain `mtk_clk_register_pll()` or FHCTL-backed `mtk_clk_register_pllfh()` based on `mtk_pllfh_data.state.fh_enable`.
- Risks: DT parsing updates `pllfh_data.state.base` with a shared `of_iomap()` result and unmapping is deferred to unregister; incorrect FH-compatible node or clock IDs silently fall back to non-FH PLLs. The file assumes `fhctl_get_ops()` and offset tables are valid for the selected `fh_ver`.
- Study notes: this is mostly a wrapper layer; the interesting logic is the decision to swap only the `set_rate` implementation while reusing ordinary PLL prepare/recalc/determine callbacks.

## `sources/bpf-next/drivers/clk/mediatek/clk-pllfh.h`
- Purpose: data model for MediaTek PLL frequency hopping.
- Important symbols: `struct fh_pll_state`, `struct fh_pll_data`, `struct mtk_pllfh_data`, `struct fh_pll_regs`, `struct mtk_fh`, and `struct fh_operation`.
- Dependencies: base PLL type `struct mtk_clk_pll` from `clk-pll.h`.
- Integration role: platform code provides per-PLL FH metadata; `clk-pllfh.c` populates runtime register pointers and operation tables before registering a hybrid PLL/FH clock.
- Risks: `struct mtk_fh` embeds `struct mtk_clk_pll`, so layout assumptions matter for `container_of` conversions like `to_mtk_fh()`. Most fields are hardware-encoding details with no validation here.
- Study notes: treat this as a descriptor/schema header; the operational behavior lives in `clk-pllfh.c` and the FHCTL backend.

## `sources/bpf-next/drivers/clk/mediatek/reset.c`
- Purpose: generic MediaTek reset-controller implementation supporting both simple bit-set/clear-in-place registers and separate set/clear register layouts.
- Important symbols: `mtk_reset_update()`/`mtk_reset_update_set_clr()`, ops tables `mtk_reset_ops` and `mtk_reset_ops_set_clr`, `reset_xlate()`, and exported `mtk_register_reset_controller_with_dev()`.
- Dependencies: `regmap`, Linux reset-controller framework, and descriptor types from `reset.h`.
- Integration role: MediaTek clock drivers can attach reset control to the same syscon/regmap-backed block during probe.
- Risks: translated reset IDs depend on `rst_idx_map`; bad tables produce wrong reset lines rather than obvious failures. The set/clear variant assumes deassert register is exactly `+0x4` from assert register.
- Study notes: small file, but important because `clk-mtk.c` can optionally register reset control as part of the same provider lifecycle.

## `sources/bpf-next/drivers/clk/mediatek/reset.h`
- Purpose: reset-controller descriptor definitions and MediaTek reset register constants.
- Important symbols: `RST_NR_PER_BANK`, `enum mtk_reset_version`, `struct mtk_clk_rst_desc`, `struct mtk_clk_rst_data`, and exported registration prototype.
- Dependencies: Linux reset-controller API and `regmap`-backed runtime struct use.
- Integration role: SoC-specific clock/reset drivers describe bank offsets and optional logical-index remapping through `mtk_clk_rst_desc`.
- Risks: `rst_bank_ofs`/`rst_idx_map` are mutable pointer types (`u16 *`), not `const`, even though the description is conceptually static; callers must keep backing storage alive.
- Study notes: this header is simple but explains the two supported hardware reset models and how logical DT indices can be remapped.

## `sources/bpf-next/drivers/clk/meson/Kconfig`
- Purpose: Kconfig menu for Amlogic Meson clock support, split into reusable helper modules and SoC-specific controller drivers.
- Important symbols/configuration: reusable tristates such as `COMMON_CLK_MESON_REGMAP`, `COMMON_CLK_MESON_PLL`, `COMMON_CLK_MESON_DUALDIV`, `COMMON_CLK_MESON_AO_CLKC`; SoC options like `COMMON_CLK_A1_PLL`, `COMMON_CLK_AXG_AUDIO`, `COMMON_CLK_T7_PERIPHERALS`.
- Dependencies: uses `select`/`imply` to pull in `REGMAP`, `MFD_SYSCON`, `RESET_CONTROLLER`, `COMMON_CLK_SCMI`, `AUXILIARY_BUS`, and other Meson helper blocks.
- Integration role: determines which helper objects and platform drivers are built; also documents high-level SoC coverage and expected architecture constraints.
- Risks: extensive `select` chains mean enabling one SoC driver can pull in many common components automatically; some configurations default on under `ARCH_MESON`.
- Study notes: read with `meson/Makefile` to map config symbols to actual object files.

## `sources/bpf-next/drivers/clk/meson/Makefile`
- Purpose: build map from Kconfig symbols to Meson clock driver objects.
- Important symbols/configuration: shared helpers (`clk-regmap.o`, `clk-pll.o`, `meson-clkc-utils.o`, etc.) and SoC/controller objects (`a1-pll.o`, `axg.o`, `axg-audio.o`, `t7-peripherals.o`).
- Dependencies: direct reflection of `CONFIG_COMMON_CLK_*` symbols from `Kconfig`.
- Integration role: shows module granularity and which SoC drivers are multi-object vs single-object builds.
- Risks: none in logic; main value is build visibility.
- Study notes: use this as an index for where a config symbol lands in the tree.

## `sources/bpf-next/drivers/clk/meson/a1-peripherals.c`
- Purpose: Amlogic A1 peripherals clock-controller definition as a large static graph of `clk_regmap`, fixed-factor, mux, divider, gate, and dual-divider clocks.
- Important symbols: register offsets for A1 peripheral clock block; reusable parent tables such as `a1_sys_parents`, `a1_dsp_parents`, `a1_pwm_*_parents`; major clock chains for `sys`, DSPA/DSPB, RTC/32k, PWM A-F, SPI/SPIFC, USB bus, SD/eMMC, PSRAM, DMC, CECA/B 32k; provider table `a1_peripherals_hw_clks`.
- Dependencies: Meson helpers `clk-regmap`, `clk-dualdiv`, `meson-clkc-utils`, and DT clock IDs from `amlogic,a1-peripherals-clkc.h`.
- Integration role: pure data-driven provider consumed by generic `meson_clkc_mmio_probe`; exports a dense clock-ID-to-`clk_hw` array for DT clients.
- Risks: heavy use of `CLK_IGNORE_UNUSED` on peripheral gates preserves legacy behavior but can mask unused-clock cleanup issues. Many clocks use `*_ro_ops`, so runtime rate/parent changes are intentionally blocked even though topology is exposed. The graph is large and hand-authored, so parent-ID/table mismatches are an obvious maintenance hazard.
- Study notes: the file follows repeatable patterns: mux -> divider -> gate chains, plus bulk pclk gates via `MESON_PCLK`. The final `a1_peripherals_hw_clks[]` array is the best summary of externally visible clock IDs.

## `sources/bpf-next/drivers/clk/meson/a1-pll.c`
- Purpose: Amlogic A1 PLL clock provider defining fixed PLL, HiFi PLL, and derived `fclk_div{2,3,5,7}` outputs.
- Important symbols: register offsets under the A1 analog control block; `a1_fixed_pll_dco`, `a1_fixed_pll`, `a1_hifi_pll`; initialization sequences `a1_hifi_pll_init_regs`; fixed-factor divider clocks and critical gated outputs like `a1_fclk_div2`, `a1_fclk_div3`, `a1_fclk_div5`.
- Dependencies: Meson PLL/regmap helpers and DT clock IDs from `amlogic,a1-pll-clkc.h`.
- Integration role: registered through generic `meson_clkc_mmio_probe`, providing parent sources used later by the A1 peripherals driver.
- Risks: critical flags encode firmware/bootloader dependencies rather than runtime ownership, so these clocks are intentionally kept on. PLL init values are hard-coded magic sequences; correctness depends entirely on matching the intended silicon block.
- Study notes: smaller and easier than `a1-peripherals.c`; it shows the typical Meson pattern of DCO clock + post-divider/gate + exported derived fixed factors.

## `sources/bpf-next/drivers/clk/meson/axg-aoclk.c`
- Purpose: Always-on clock controller for Meson AXG, including AO peripheral gates, 32k clock generation, SARADC clocking, and AO reset metadata.
- Important symbols: `AXG_AO_GATE` macro for pclk gates; 32k chain `axg_ao_cts_oscin -> axg_ao_32k_pre -> axg_ao_32k_div -> axg_ao_32k_sel -> axg_ao_32k`; SARADC mux/div/gate; `axg_ao_reset[]`; provider data `axg_ao_clkc_data`.
- Dependencies: Meson AO helpers from `meson-aoclk.h`, `clk-regmap`, `clk-dualdiv`, DT bindings for AO clocks/resets.
- Integration role: `meson_aoclkc_probe` consumes the static descriptor and also exposes reset lines for AO devices.
- Risks: many AO gates are `CLK_IGNORE_UNUSED`, again reflecting firmware legacy. `axg_ao_clk81` intentionally preserves a historical global clock name for PWM compatibility, which is called out in comments as technical debt.
- Study notes: this file is a compact example of Meson AO-provider structure, with both clocks and resets in one descriptor.

## `sources/bpf-next/drivers/clk/meson/axg-audio.c`
- Purpose: large macro-driven clock graph for AXG/G12A/SM1 audio clock controllers, covering bus gates, master clocks, sample clocks, TDM routes, pad outputs, PDM/SPDIF, and SM1-specific additions.
- Important symbols: helper macros `AUD_GATE`, `AUD_MUX`, `AUD_DIV`, `AUD_SCLK_DIV`, `AUD_TRIPHASE`, `AUD_PHASE`; variant-specific clock arrays `axg_audio_hw_clks`, `g12a_audio_hw_clks`, `sm1_audio_hw_clks`; probe `axg_audio_clkc_probe()`.
- Dependencies: Meson clock helpers (`clk-regmap`, `clk-phase`, `sclk-div`, `meson-clkc-utils`), auxiliary bus for reset sidecars, regmap MMIO, reset framework, and DT clock IDs from `axg-audio-clkc.h`.
- Integration role: one driver supports three compatible strings with variant-specific clock inventories and max-register limits; probe registers every non-input clock, installs the OF provider, and optionally creates an auxiliary reset device.
- Risks: macro density hides register semantics and makes review difficult; array sparsity and variant sharing require careful ID alignment. The probe skips “input clocks” by assuming indices before `AUD_CLKID_DDR_ARB` are pre-populated, so binding/header consistency is critical.
- Study notes: the file is best read by topology class rather than top-to-bottom. First understand the macros, then the master-clock chains, then the final variant-specific `hw_clks` arrays.

## `sources/bpf-next/drivers/clk/meson/axg.c`
- Purpose: main Meson AXG clock controller defining PLLs, MPLLs, fixed-factor fclks, PCIe clocks, `clk81`, storage clocks, VPU/VAPB/video clocks, general-purpose clock, and broad EE/AO peripheral gates.
- Important symbols: large register map under `HHI_*`; PLL blocks `axg_sys_pll`, `axg_fixed_pll`, `axg_gp0_pll`, `axg_hifi_pll`, `axg_pcie_pll`; MPLL chains `axg_mpll{0..3}`; major consumer clocks `axg_clk81`, `axg_sd_emmc_*`, `axg_vpu*`, `axg_vapb*`, `axg_vclk*`, `axg_cts_encl`, `axg_gen_clk`; provider table `axg_hw_clks`.
- Dependencies: Meson helper implementations for regmap PLLs/MPLLs plus `meson_clkc_syscon_probe`, and DT IDs from `axg-clkc.h`.
- Integration role: central AXG clock provider for the EE domain; many downstream drivers depend on its named outputs, and other Meson blocks here reuse its clocks as parents.
- Risks: numerous `CLK_IS_CRITICAL` and `CLK_IGNORE_UNUSED` flags encode bootloader/firmware coupling. Parent tables intentionally omit some hardware options “too precious” or reserved for debug, so exposed topology is a policy-filtered subset of hardware capability. Large static arrays make ID drift a maintenance risk.
- Study notes: the file combines several recurring Meson patterns: DCO + divider/gate PLLs, mux/div/gate trees, and final clock-ID export array. `axg_hw_clks[]` is the external ABI surface; the earlier definitions explain how each ID is built.
