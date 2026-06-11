## `sources/bpf-next/drivers/clk/tegra/clk.h`
- Internal Tegra clock-framework header: defines CAR register offsets, reset/enable banks, valid enable masks for Tegra210, and the core data structures for sync sources, fractional dividers, PLLs, peripheral gates, super muxes, SDMMC muxes, init tables, and DT/dev lookup plumbing.
- Important symbols are the flag sets (`TEGRA_DIVIDER_*`, `TEGRA_PLL_*`, `TEGRA_PERIPH_*`, `TEGRA20/210_*`), constructor macros such as `TEGRA_CLK_PERIPH` / `TEGRA_INIT_DATA*`, and the many `tegra_clk_register_*()` prototypes that form the internal registration ABI between SoC-specific clock init code and generic Tegra clock implementations.
- Integration is entirely with the common clock framework, DT/provider registration, PMC/CAR MMIO access, and optional EMC support under `CONFIG_TEGRA124_CLK_EMC`; main risk is misuse of register/flag contracts causing invalid writes or bad rate programming, especially because the header exposes raw offsets, magic validation values, and callback-heavy PLL parameter contracts.

## `sources/bpf-next/drivers/clk/tegra/cvb.c`
- Implements CVB-to-OPP translation for Tegra: it computes voltages from polynomial CVB coefficients, rounds/clamps them to rail constraints, and publishes/removes operating points via the OPP library.
- Key routines are `get_cvb_voltage()`, `round_cvb_voltage()`, `build_opp_table()`, `tegra_cvb_add_opp_table()`, and `tegra_cvb_remove_opp_table()`; matching is by `speedo_id` and `process_id`, and table walking stops at `MAX_DVFS_FREQS`, `freq == 0`, or `freq > max_freq`.
- Dependencies are Linux OPP APIs and the table/schema from `cvb.h`; visible risk is that `round_cvb_voltage()` behaves oddly if `align->step_uv == 0` because it substitutes `1000` for the divisor but still multiplies by `align->step_uv`, so callers likely must provide a nonzero step.

## `sources/bpf-next/drivers/clk/tegra/cvb.h`
- Schema/header for Tegra CVB handling: defines rail alignment, polynomial coefficients, per-frequency entries, optional DFLL tuning data, and the full `cvb_table` consumed by `cvb.c`.
- Important constants and layouts are `MAX_DVFS_FREQS`, `struct rail_alignment`, `struct cvb_coefficients`, `struct cvb_table_freq_entry`, `struct cvb_cpu_dfll_data`, and `struct cvb_table`; the exported API is just add/remove OPP table helpers.
- Integration role is as a shared contract between Tegra clock/DVFS code and OPP-building logic; study note is that `speedo_scale` and `voltage_scale` are explicit table metadata, so table authors must encode units carefully rather than assuming raw millivolts.

## `sources/bpf-next/drivers/clk/tenstorrent/Kconfig`
- Adds the `TENSTORRENT_ATLANTIS_PRCM` build option for the Atlantis PRCM clock controller as a tristate, defaulting on `ARCH_TENSTORRENT`.
- It depends on `ARCH_TENSTORRENT || COMPILE_TEST` and selects `REGMAP_MMIO`, `AUXILIARY_BUS`, and `MFD_SYSCON`, which matches the implementation’s regmap-based MMIO access and auxiliary reset-device creation.
- Integration is straightforward Kconfig gating for the Atlantis driver; study note is that the help text scopes support to multiple controller domains, but the visible C driver currently only matches the RCPU PRCM block.

## `sources/bpf-next/drivers/clk/tenstorrent/Makefile`
- Single build rule: `obj-$(CONFIG_TENSTORRENT_ATLANTIS_PRCM) += atlantis-prcm.o`.
- This ties the Atlantis driver directly to the Kconfig symbol with no subcomponents or shared objects.
- Integration risk is low here; the file confirms the driver is currently monolithic rather than split by domain/reset/clock helpers.

## `sources/bpf-next/drivers/clk/tenstorrent/atlantis-prcm.c`
- Full Tenstorrent Atlantis PRCM clock driver: defines custom CCF clock types for muxes, gates, shared gates, dividers, fixed factors, and PLLs; instantiates a static RCPU/NOC clock tree; probes via regmap and registers a onecell provider plus an auxiliary reset device.
- Important pieces are the per-clock structs around `struct atlantis_clk_common`, the clock ops (`atlantis_clk_*_ops`), the macro-based static clock declarations (`ATLANTIS_PLL_DEFINE`, `ATLANTIS_MUX_DEFINE`, etc.), shared gate refcount handling with `refcount_lock`, and the `atlantis_rcpu_clks[]` / `atlantis_prcm_rcpu_data` tables that map dt-binding IDs to `clk_hw`.
- Dependencies are dt-bindings for Atlantis RCPU clocks, regmap MMIO, auxiliary bus, and the common clock framework; visible risks are that divider clocks are read-only/recalc-only despite carrying `flags`, shared-gate software refcounts are not synchronized to boot-time hardware state, and the OF match table only exposes `"tenstorrent,atlantis-prcm-rcpu"` even though the Kconfig/help text mentions additional domains.

## `sources/bpf-next/drivers/clk/thead/Kconfig`
- Defines `CLK_THEAD_TH1520_AP`, a boolean clock-driver option for the T-HEAD TH1520 AP subsystem.
- It depends on `ARCH_THEAD || COMPILE_TEST` and `64BIT`, defaults on `ARCH_THEAD`, and selects `REGMAP_MMIO`, matching the implementation’s 64-bit SoC assumptions and regmap-backed MMIO driver model.
- Integration note: the help text says AP subsystem only, but the visible C file also contains a separate `"thead,th1520-clk-vo"` provider path for VO gates.

## `sources/bpf-next/drivers/clk/thead/Makefile`
- Single-object build rule: `obj-$(CONFIG_CLK_THEAD_TH1520_AP) += clk-th1520-ap.o`.
- This means AP and VO support share the same object and Kconfig gate.
- There is no finer build split for PLL/divider/gate helpers; all logic lives in one compilation unit.

## `sources/bpf-next/drivers/clk/thead/clk-th1520-ap.c`
- Large TH1520 clock controller driver implementing PLLs, muxes, dividers, fixed factors, and gates for AP and VO domains, plus a DVFS-aware `c910` CPU clock scheme that reprograms an alternate parent and keeps `c910_bus_clk` under 750 MHz through a notifier.
- Important symbols are the `ccu_*` types and helpers, `clk_pll_ops`, `ccu_div_ops`, `c910_clk_ops`, the fixed PLL configuration tables (`cpu_pll_cfgs`, `gmac_pll_cfg`, etc.), the static per-domain clock arrays, and `th1520_ap_platdata` / `th1520_vo_platdata` that drive probe-time registration.
- Dependencies are dt-bindings, regmap MMIO, generic `clk_mux_ops`/`clk_gate_ops`, and notifier support; visible risks are hardcoded PLL assumptions (`REFDIV=1`, table-driven nearest-rate selection only), minimal error checking around many `clk_set_rate/clk_set_parent` paths, and a lot of static topology encoded in C that must stay aligned with dt-binding IDs and register layouts.

## `sources/bpf-next/drivers/clk/ti/Kconfig`
- Adds `COMMON_CLK_TI_ADPLL`, a tristate for the dm814x ADPLL common-clock driver.
- It depends on `ARCH_OMAP2PLUS || COMPILE_TEST` and defaults to `y` on `SOC_TI81XX`, reflecting that ADPLL support is optional even inside the larger TI clock stack.
- Integration note: this symbol is separate from the legacy OMAP clock objects built under `CONFIG_ARCH_OMAP2PLUS`.

## `sources/bpf-next/drivers/clk/ti/Makefile`
- Build orchestration for TI clock drivers: under `CONFIG_ARCH_OMAP2PLUS` it assembles a shared `clk-common` set plus SoC-specific init objects; independently it adds `adpll.o` when `CONFIG_COMMON_CLK_TI_ADPLL` is enabled.
- The file shows the split between the older OMAP/TI clock framework pieces (`clock.h`, clkctrl, DPLL/APLL helpers, SoC init files) and the newer standalone ADPLL common-clock driver.
- Study note: this layout matters because `adpll.c` can build outside full OMAP2PLUS SoC builds, while the other TI clock files are tightly coupled to that stack.

## `sources/bpf-next/drivers/clk/ti/adpll.c`
- Implements a device-tree-driven dm814x ADPLL driver that creates a composite internal clock tree around a DCO, N2/M2/M3 dividers, bypass muxes, gates, and clock outputs for both ADPLL-S and ADPLL-LJ variants.
- Key machinery includes `struct ti_adpll_data`, the clock index enums, per-variant platform data, helper builders (`ti_adpll_init_divider/mux/gate/fixed_factor/clkout`), DCO ops in `ti_adpll_ops`, child-tree setup in `ti_adpll_init_children_adpll_s/_lj`, and provider registration through `of_clk_add_provider`.
- Dependencies are heavy CCF usage, DT parent/output naming, direct MMIO plus spinlock-protected register access, and TI-specific register conventions; visible risks are that `ti_adpll_prepare()` ignores the return value of `ti_adpll_wait_lock()`, error text in `ti_adpll_init_inputs()` is misleading, and the driver mixes devm-managed registrations with manual lookup/unregister cleanup that needs careful ownership reasoning.

## `sources/bpf-next/drivers/clk/ti/apll.c`
- Contains two APLL implementations: DRA7 APLL enable/disable logic using lock polling and OMAP2 APLL support with fixed-rate recalc plus autoidle hooks; both are registered from DT setup helpers.
- Important symbols are `dra7_apll_enable()/disable()/is_enabled()`, `omap_clk_register_apll()`, `of_dra7_apll_setup()`, `omap2_apll_*` ops, and `omap2_apll_hwops`; these rely on `struct clk_hw_omap`, `struct dpll_data`, and low-level TI clock register access via `ti_clk_ll_ops`.
- Integration is with TI’s legacy OMAP clock framework and DT-based early registration (`CLK_OF_DECLARE`); visible risk is `omap2_apll_set_autoidle()` reading `autoidle_reg` but writing back through `control_reg`, which is unusual enough to merit verification against hardware docs.

## `sources/bpf-next/drivers/clk/ti/autoidle.c`
- Provides global autoidle management for TI/OMAP clocks, both through per-clock `clk_hw_omap` ops (`allow_idle`/`deny_idle`) and through a generic DT-discovered list of registers carrying `ti,autoidle-shift`.
- Key symbols are `struct clk_ti_autoidle`, the global `autoidle_clks` list and `autoidle_spinlock`, `_omap2_clk_{deny,allow}_idle()`, `of_ti_clk_autoidle_setup()`, and the top-level `omap2_clk_enable_autoidle_all()` / `omap2_clk_disable_autoidle_all()`.
- Dependencies are TI low-level register ops and the OMAP clock wrapper types; visible risk is unbalanced usage causing `autoidle_count` underflow because `_omap2_clk_allow_idle()` decrements without a guard.

## `sources/bpf-next/drivers/clk/ti/clk-2xxx.c`
- OMAP2 init file: mostly static alias tables (`ti_dt_clk`) for common, 2420-specific, and 2430-specific clocks, plus boot-time initialization that registers aliases, disables autoidle, enables a required clock set, and logs key rates.
- Important configuration is in `omap2xxx_clks`, `omap2420_clks`, `omap2430_clks`, `enable_init_clks[]`, and `omap2xxx_dt_clk_init()` with SoC selection wrappers `omap2420_dt_clk_init()` / `omap2430_dt_clk_init()`.
- Integration is with TI DT alias registration, `omap2xxx_clkt_vps_init()`, and generic TI init helpers; study note is that this file is topology/boot-policy data, not clock math, and errors from `clk_get_sys()` in the rate print path are not checked here.

## `sources/bpf-next/drivers/clk/ti/clk-33xx.c`
- AM33xx clock init data: defines `omap_clkctrl_reg_data` tables for many CM modules, alias mappings for legacy names, and an init routine that registers clocks, disables autoidle, enables critical clocks, and applies timer/watchdog parent workarounds.
- Important items are the numerous `am3_*_clkctrl_regs` tables, `am3_clkctrl_data`, `am33xx_clks[]`, and `am33xx_dt_clk_init()`; notable special handling is for timer 3/6 parents and switching `wdt1_fck` to the PRCM 32 KHz source.
- Dependencies are TI clkctrl infrastructure plus `dt-bindings/clock/am3.h`; visible risk is largely operational rather than structural: direct `clk_get_sys()` / `clk_set_parent()` calls are assumed to succeed, and boot correctness depends on these hardcoded workarounds.

## `sources/bpf-next/drivers/clk/ti/clk-3xxx.c`
- OMAP3/AM35xx init and quirk file: defines custom `clk_hw_omap_ops` for modules whose IDLEST or companion-clock bits do not follow the default pattern, plus SoC-specific DT alias registration and DPLL5 USB workaround logic.
- Key symbols are the `omap3430es2_*find_idlest()` helpers, `am35xx_*find_idlest()/find_companion()`, the exported `clkhwops_*` descriptors, the alias tables (`omap3xxx_clks`, `omap3430es1_clks`, etc.), and `omap3_clk_lock_dpll5()`.
- Integration is with TI’s legacy clock enable/idle polling model and SoC boot init; visible risk is weak error handling around `clk_get()` / `clk_set_rate()` in the DPLL5 workaround path, but the file’s main value is documenting hardware-specific enable-status quirks.

## `sources/bpf-next/drivers/clk/ti/clk-43xx.c`
- AM43xx init data file: defines clkctrl register/bit descriptions for many CM modules, DT aliases, and a boot fixup that reparents the CPSW CPTS reference clock to avoid PTP clockcheck failures.
- Important structures are `am4_*_clkctrl_regs`, `am4_clkctrl_data`, `am438x_clkctrl_data`, `am43xx_clks[]`, and `am43xx_dt_clk_init()`; bit-data tables describe extra gates/muxes such as GPIO debounce clocks and USB SS reference clocks.
- Dependencies are TI clkctrl plumbing and `dt-bindings/clock/am4.h`; visible risk is the same as other init files: the CPTS reparenting sequence assumes clocks exist and the chosen parent is always valid.

## `sources/bpf-next/drivers/clk/ti/clk-44xx.c`
- OMAP4 init file with extensive clkctrl data for ABE, L3/L4, USB, DSS, GPU, timers, and security blocks, plus legacy alias registration and boot-time locking/programming of USB and ABE DPLLs.
- Important pieces are the many `omap4_*_clkctrl_regs`/bit-data tables, `omap4_clkctrl_data`, `omap44xx_clks[]`, and `omap4xxx_dt_clk_init()`; this file also encodes many mux/divider/gate subclocks that exist as clkctrl register bits rather than standalone hardware blocks.
- Dependencies are TI clkctrl infrastructure, OMAP4 dt-bindings, and runtime clock APIs; visible risk is alias fragility in such a large string-mapped table, with one obvious inconsistent alias string (`"l3_init-clkctrl:0038:10"` vs the surrounding `"l3-init-clkctrl:*"` names) that looks typo-prone.

## `sources/bpf-next/drivers/clk/ti/clk-54xx.c`
- OMAP5 init file: similar to OMAP4 but with OMAP5 register maps and boot-time programming for ABE and USB DPLLs, including parent switching to `sys_32k_ck` before locking ABE-related clocks.
- Important symbols are `omap5_*_clkctrl_regs`, `omap5_clkctrl_data`, `omap54xx_clks[]`, and `omap5xxx_dt_clk_init()`; notable policy choices are setting both ABE DPLL and its bypass/ref parents, then programming USB DPLL and M2 output rates.
- Dependencies are TI clkctrl infrastructure, OMAP5 dt-bindings, and common clock runtime APIs; visible risks are boot-order sensitivity and sparse error handling around repeated `clk_get_sys()` / `clk_set_*()` calls, since these init paths directly enforce platform stability assumptions.
