## `sources/bpf-next/drivers/clk/renesas/rcar-usb2-clock-sel.c`
- Purpose: small built-in Renesas platform driver exposing a single clock gate-like `clk_hw` for R-Car Gen3 USB2 clock selection, while also programming `USB20_CLKSET0` for the special EXTAL-only case.
- Important symbols: `usb2_clock_sel_priv` stores MMIO base, bulk clocks `ehci_ohci`/`hs-usb-if`, shared resets, and detected `usb_extal`/`usb_xtal` presence; `CLKSET0_EXTAL_ONLY` is the key register encoding; `usb2_clock_sel_enable()` deasserts reset, enables both input clocks, then writes selector state.
- Dependencies/config: Linux CCF (`clk_hw`, `clk_bulk_*`), reset framework, runtime PM, OF provider registration, and `compatible = "renesas,rcar-gen3-usb2-clock-sel"`.
- Integration role: acts as a compatibility shim. Comment explicitly says the hardware is mux-like, but the driver presents it as a gate because EHCI/OHCI consumers do not use `clk_set_parent()`.
- Risks: probe/runtime PM paths use `pm_runtime_get_sync()` without checking its return value; suspend/resume also ignore failure. `dev_set_drvdata()` and `platform_set_drvdata()` are redundant. EXTAL/XTAL detection is presence-by-rate only, so odd firmware/clock-provider behavior could misclassify.
- Study notes: the only register touched is `USB20_CLKSET0`; the “EXTAL only” write happens only when `usb_extal` exists and `usb_xtal` does not.

## `sources/bpf-next/drivers/clk/renesas/renesas-cpg-mssr.c`
- Purpose: main Renesas CPG/MSSR implementation for multiple SoC families, covering core clock registration, MSTP module clocks, reset-controller support, reserved-clock handling, and PM-domain integration.
- Important symbols: `cpg_mssr_priv` is the central state object; register-layout tables (`mstpsr`, `smstpcr`, `srcr`, `srstclr`, plus Gen4/RZ_T2H variants) drive family-specific MMIO behavior; `cpg_mstp_clock_endisable()` is the core gate path; `cpg_mssr_clk_src_twocell_get()` resolves DT `(CPG_CORE|CPG_MOD, id)` requests.
- Dependencies/config: common clock framework, OF clock provider API, generic PM domains, optional reset-controller support under `CONFIG_RESET_CONTROLLER`, PSCI-assisted suspend/resume save/restore under `CONFIG_PM_SLEEP && CONFIG_ARM_PSCI_FW`, SoC-specific `*_cpg_mssr_info` tables from elsewhere, and `dt-bindings/clock/renesas-cpg-mssr.h`.
- Integration role: generic backend shared by many Renesas SoC description files. It maps sparse DT module IDs into packed array indices, exposes clocks and resets to other drivers, and attaches PM clocks to consumers based on DT references.
- Risks: global singletons `cpg_mssr_priv` and `cpg_mssr_clk_domain` assume one active instance shape at a time; `cpg_mssr_attach_dev()` scans consumer `clocks` properties dynamically and only adds the first qualifying clock to PM via `goto found`; reset/status logic differs materially by `reg_layout`, so SoC data mistakes would cause silent misprogramming. `cpg_mssr_reserved_init()` depends on `/soc` reserved children and DT conventions rather than explicit assignment metadata.
- Study notes: RZ/T2H is the most special case here, with split register blocks, MRCR reset handling, mandatory dummy reads/delays, and different reset count semantics than module-clock count.

## `sources/bpf-next/drivers/clk/renesas/renesas-cpg-mssr.h`
- Purpose: shared data-model header for Renesas CPG/MSSR drivers and SoC tables.
- Important symbols: `struct cpg_core_clk`, `struct mssr_mod_clk`, `struct cpg_mssr_pub`, `struct cpg_mssr_info`; helper macros such as `DEF_FIXED`, `DEF_DIV6P1`, `DEF_MOD`, `DEF_MOD_STB`; packing macros `MOD_CLK_PACK` and `MOD_CLK_PACK_10`.
- Dependencies/config: depends on Linux notifier types and on `MOD_CLK_BASE`/clock cell conventions from Renesas clock bindings included indirectly by users.
- Integration role: ABI between generic code in `renesas-cpg-mssr.c` and per-SoC clock tables. The header defines how SoC files describe early clocks, exported core clocks, module clocks, critical clocks, PM clocks, and custom registration callbacks.
- Risks: packed-ID macros are easy to misuse; the same `id` namespace mixes raw core IDs with packed module IDs offset by `MOD_CLK_BASE`. Header formatting suggests some comments were reindented oddly, but semantics are clear.
- Study notes: `reg_layout` is the key switch controlling most backend behavior; understanding `num_total_core_clks` vs `num_core_clks` vs `last_dt_core_clk` is necessary to read registration code.

## `sources/bpf-next/drivers/clk/renesas/rzg2l-cpg.c`
- Purpose: CPG driver for RZ/G2L-family SoCs with richer clock primitives than classic MSSR, including programmable dividers/muxes, PLLs, DSI/PLL5 handling, module ON/MON clocks, MSTOP reference counting, resets, PM domains, and debugfs visibility.
- Important symbols: `rzg2l_cpg_priv`; `clk_hw_data`, `div_hw_data`, `sd_mux_hw_data`; `mod_clock` plus `mstop`; notifier helpers `rzg2l_cpg_sd_clk_mux_notifier()` and `rzg3s_cpg_div_clk_notifier()`; DSI/PLL5 pipeline functions like `rzg2l_cpg_get_foutpostdiv_rate()`, `rzg2l_cpg_dsi_div_set_divider()`, and `rzg2l_cpg_sipll5_set_rate()`.
- Dependencies/config: Linux CCF, reset controller, generic PM domains, debugfs, OF clock provider, SoC-specific `rzg2l_cpg_info` from other files, and clock metadata from `rzg2l-cpg.h`.
- Integration role: this is the family-specific clock provider for newer Renesas parts where module clock enable, MSTOP standby state, and resets are tightly coupled. It also auto-creates an always-on genpd that adds eligible module clocks to device PM.
- Risks: several global statics (`dsi_div_target`, `dsi_div_ab_desired`) make DSI divider state process-global rather than per-device. Shared-MSTOP logic is subtle and depends on registration order/reference counts being correct. Some reset and clock enable paths optimistically write then poll, with rollback only in some cases.
- Study notes: the most nontrivial path is the DSI video clock chain: DSI divider determines target divider, stores mux/div params in `priv`, then parent clocks consume that derived state during their own `determine_rate`/`set_rate`.

## `sources/bpf-next/drivers/clk/renesas/rzg2l-cpg.h`
- Purpose: descriptor header for the RZ/G2L CPG family.
- Important symbols: register/bit macros (`CPG_SIPLL5_*`, `CPG_PL5_SDIV`, `CPG_RST_MON`, `MSTOP(...)`), clock descriptor `struct cpg_core_clk`, module/reset descriptors `struct rzg2l_mod_clk` and `struct rzg2l_reset`, SoC descriptor `struct rzg2l_cpg_info`, and macro builders like `DEF_G3S_DIV`, `DEF_SD_MUX`, `DEF_COUPLED`, `DEF_RST_MON`.
- Dependencies/config: Linux notifier type, generic clock binding IDs such as `MOD_CLK_BASE`, and consumers in `rzg2l-cpg.c`.
- Integration role: encodes the contract for per-SoC tables: core clock kinds, divider encoding, mux tables, invalid/max-rate constraints, MSTOP sharing, coupled module clocks, no-PM module lists, and critical reset lists.
- Risks: many fields have overloaded meaning by `type`; e.g. `conf`/`sconf` packing, `default_rate` vs `max_rate`, and notifier callbacks are only valid for selected clock types. Incorrect table definitions would fail at runtime, not compile time.
- Study notes: `DEF_G3S_DIV` and `DEF_SD_MUX` are where notifier-backed safety rules are injected; `MSTOP(name, bitmask)` packs bus register offset and mask into one `u32`.

## `sources/bpf-next/drivers/clk/renesas/rzv2h-cpg.c`
- Purpose: RZ/V2H(P) CPG implementation, extending the newer Renesas style with PLL/PLLDSI programming, dynamic dividers, static muxes, module ON/MON gating, MSTOP reference counting, reset controller support, and PM clock domains.
- Important symbols: `rzv2h_cpg_priv`; PLL search helpers `rzv2h_get_pll_pars()` and `rzv2h_get_pll_divs_pars()`; core clock wrappers `pll_clk`, `ddiv_clk`, `rzv2h_ff_mod_status_clk`, `rzv2h_plldsi_div_clk`; module clock control via `rzv2h_mod_clock_endisable()`; reset operations via `__rzv2h_cpg_assert()`.
- Dependencies/config: Linux CCF, reset controller, PM domains, OF provider API, math helpers (`math64`, `math`, `minmax`), and SoC tables/types from `rzv2h-cpg.h`.
- Integration role: provides the hardware-specific implementation for RZ/V2H-family SoCs, including exported helper symbols for PLL parameter solving in the `"RZV2H_CPG"` namespace.
- Risks: `priv->mstop_count -= 16` intentionally rebases the allocated array so index arithmetic matches register numbering; that is clever but brittle and easy to misuse later. PLLDSI parameter caching is per-instance and shared across determine/set flows; mismatched call sequences could be hard to reason about. `rzv2h_cpg_reset_xlate()` performs linear search over reset descriptors for every translation.
- Study notes: unlike `rzg2l`, module clock IDs are synthesized from ON-register index and bit via `GET_MOD_CLK_ID()`, so array layout is tied directly to hardware bit positions.

## `sources/bpf-next/drivers/clk/renesas/rzv2h-cpg.h`
- Purpose: descriptor/header layer for RZ/V2H(P) CPG clocks, muxes, dynamic dividers, module clocks, resets, and PLL description.
- Important symbols: packed configuration structs `pll`, `ddiv`, `smuxed`, `fixed_mod_conf`; builder macros `PLL_PACK_LIMITS`, `DDIV_PACK`, `SMUX_PACK`, `BUS_MSTOP`, `DEF_PLLDSI_DIV`, `DEF_MOD_MUX_EXTERNAL`; descriptor structs `cpg_core_clk`, `rzv2h_mod_clk`, `rzv2h_reset`, `rzv2h_cpg_info`.
- Dependencies/config: Linux bitfield helpers and types; used directly by `rzv2h-cpg.c` and by SoC-specific table files not shown here.
- Integration role: central schema for per-SoC descriptions. It captures monitor-bit presence, no-RMW divider behavior, module PM eligibility, external-clock mux exceptions, and PLLDSI limit pointers.
- Risks: heavy use of packed bitfields in public structs means wrong widths or values can silently truncate. `BUS_MSTOP_NONE` is encoded as all ones, so callers must treat it as sentinel rather than real packed data.
- Study notes: `CSDIV_NO_MON` shows this family distinguishes dynamic dividers with and without monitor support; `FF_MOD_STATUS` clocks are fixed-factor clocks with custom `is_enabled()` semantics backed by module monitor bits.

## `sources/bpf-next/drivers/clk/rockchip/Kconfig`
- Purpose: Kconfig menu for Rockchip common clock support and per-SoC clock-controller drivers.
- Important symbols/configuration: top-level `COMMON_CLK_ROCKCHIP` gated by `ARCH_ROCKCHIP`; individual SoC options like `CLK_RK3568`, `CLK_RK3588`, `CLK_RV1103B`, many defaulting to `y` under matching arch or `COMPILE_TEST`.
- Dependencies/config: all entries live under `if COMMON_CLK_ROCKCHIP`; per-SoC configs depend on `ARM`, `ARM64`, or `COMPILE_TEST`.
- Integration role: build-time selection surface for the Rockchip clock subsystem. These symbols drive object inclusion in the Rockchip `Makefile`.
- Risks: broad `default y` means many drivers build by default in relevant configs, which increases compile coverage but also broadens image size if users do not prune.
- Study notes: reset support is not separately selectable here; some SoCs pair clock and reset objects in the `Makefile`.

## `sources/bpf-next/drivers/clk/rockchip/Makefile`
- Purpose: build recipe for Rockchip clock drivers.
- Important symbols/configuration: aggregates common support into `clk-rockchip.o` from shared source files (`clk.o`, `clk-pll.o`, `clk-cpu.o`, `clk-gate-grf.o`, etc.); conditionally adds `softrst.o` under `CONFIG_RESET_CONTROLLER`; maps each SoC Kconfig symbol to one or more objects.
- Dependencies/config: tightly coupled to `Kconfig` symbols such as `CONFIG_CLK_RK3588`; some SoCs also compile separate reset-only compilation units like `rst-rk3506.o`.
- Integration role: links the reusable Rockchip framework with SoC frontends.
- Risks: object naming can hide coupling; e.g. `CONFIG_CLK_RV110X` builds `clk-rv1108.o`, and several SoCs have extra `rst-*` objects that must stay in sync with clock drivers.
- Study notes: shared framework code is concentrated in `clk-rockchip-y`; per-SoC files are standalone `obj-*` entries rather than part of the shared library.

## `sources/bpf-next/drivers/clk/rockchip/clk-cpu.c`
- Purpose: implements Rockchip CPU clocks that coordinate mux/divider changes around PLL rate transitions, including both single-primary-plus-alt-parent and “multi PLL” composite variants.
- Important symbols: `struct rockchip_cpuclk`; rate lookup via `rockchip_get_cpuclk_settings()`; notifier flow through `rockchip_cpuclk_notifier_cb()` and `rockchip_cpuclk_multi_pll_notifier_cb()`; registration APIs `rockchip_clk_register_cpuclk()` and `rockchip_clk_register_cpuclk_multi_pll()`.
- Dependencies/config: Linux CCF notifiers, composite clock helpers, Rockchip-private register metadata from `clk.h`, and direct MMIO writes with caller-provided `spinlock_t`.
- Integration role: helper library used by SoC clock trees to safely change CPU-domain rates while auxiliary dividers and muxes keep CPU clocks within safe bounds during PLL reprogramming.
- Risks: correctness depends on accurate rate tables and register metadata from SoC files. Error paths in composite registration free some helper structures but the registered notifier/rate table ownership is manual and subtle. The multi-PLL path rounds requested rates to 1000 Hz before table lookup.
- Study notes: core design is notifier-driven: parent PLL change triggers PRE/POST callbacks that switch CPU domain to an alternate parent or pre-adjust dividers before the actual PLL move.

## `sources/bpf-next/drivers/clk/rockchip/clk-ddr.c`
- Purpose: DDR clock wrapper whose rate operations are delegated to Rockchip firmware via SIP/SMC calls.
- Important symbols: `struct rockchip_ddrclk`; SIP-backed ops `rockchip_ddrclk_sip_set_rate()`, `rockchip_ddrclk_sip_recalc_rate()`, `rockchip_ddrclk_sip_determine_rate()`; registration entrypoint `rockchip_clk_register_ddrclk()`.
- Dependencies/config: ARM SMCCC, Rockchip SIP interface constants from `soc/rockchip/rockchip_sip.h`, CCF, and optional mux register fields for `get_parent()`.
- Integration role: abstracts firmware-owned DRAM frequency changes as a clock provider, while still participating in the CCF.
- Risks: only `ROCKCHIP_DDRCLK_SIP` is supported; all rate changes trust secure firmware return values. The `div_shift`/`div_width` fields are stored but unused in this file.
- Study notes: this is a control-plane clock, not a pure MMIO clock; actual rate rounding and switching live behind SMC calls.

## `sources/bpf-next/drivers/clk/rockchip/clk-gate-grf.c`
- Purpose: gate clock implementation for clocks additionally controlled by GRF/regmap bits rather than standard CRU gate registers.
- Important symbols: `struct rockchip_gate_grf`; enable/disable/is_enabled ops using `regmap_update_bits()` / `regmap_test_bits()`; registration helper `rockchip_clk_register_gate_grf()`.
- Dependencies/config: regmap-based access, generic clock gate flags like `CLK_GATE_SET_TO_DISABLE` and `CLK_GATE_HIWORD_MASK`.
- Integration role: reusable helper for SoCs where selected clocks need GRF sideband writes, such as the comment’s RK3576 SAI MCLK example.
- Risks: `is_enabled()` converts regmap errors into `0`, which can mask transport failures as disabled state. HIWORD behavior is encoded manually rather than by standard CCF helpers.
- Study notes: unlike normal gate helpers, this one treats GRF as the authoritative state source and is independent of MMIO spinlocks.

## `sources/bpf-next/drivers/clk/rockchip/clk-half-divider.c`
- Purpose: composite-clock helper with a custom “half divider” formula where effective divisor is `(2 * val + 3) / 2`.
- Important symbols: `_is_best_half_div()`, `clk_half_divider_recalc_rate()`, `clk_half_divider_bestdiv()`, `clk_half_divider_set_rate()`, and registration API `rockchip_clk_register_halfdiv()`.
- Dependencies/config: CCF composite helpers, optional mux/gate pieces, raw MMIO divider programming, caller-provided lock.
- Integration role: lets Rockchip SoC tables instantiate branches whose hardware divider does not match the standard integer-divider model.
- Risks: arithmetic is specialized and easy to misunderstand; best-div search mixes parent-rate retuning and custom rounding policy. Error cleanup in registration only frees `gate`/`mux`, not `div`, after composite registration failure.
- Study notes: the code supports standard composite topologies but swaps in custom divider ops only for the divider component.

## `sources/bpf-next/drivers/clk/rockchip/clk-inverter.c`
- Purpose: exposes a 1-bit clock phase inverter as a clock whose phase is either `0` or `180` degrees.
- Important symbols: `struct rockchip_inv_clock`; `rockchip_inv_get_phase()` / `rockchip_inv_set_phase()`; registration helper `rockchip_clk_register_inverter()`.
- Dependencies/config: CCF phase ops, MMIO access, optional HIWORD mask semantics, caller-provided lock for RMW mode.
- Integration role: small utility clock type used where hardware expresses phase inversion as a single bit rather than a full phase selector.
- Risks: only multiples of 180 are accepted; any other phase returns `-EINVAL`. Non-HIWORD path assumes `lock` is valid because it performs explicit locking.
- Study notes: `set_phase()` writes `val` directly into the selected bit position, so the encoding is strictly boolean inversion.

## `sources/bpf-next/drivers/clk/rockchip/clk-mmc-phase.c`
- Purpose: MMC sample/drive clock phase implementation for Rockchip hosts, with both coarse 90-degree steps and fine delay-element tuning, plus notifier-based phase restoration across parent-rate drops.
- Important symbols: `struct rockchip_mmc_clock`; phase math in `rockchip_mmc_get_phase()` / `rockchip_mmc_set_phase()`; notifier `rockchip_mmc_clk_rate_notify()`; registration API `rockchip_clk_register_mmc()`.
- Dependencies/config: CCF phase ops and notifiers, optional GRF-backed regmap writes, direct MMIO fallback, Rockchip-specific delay assumptions.
- Integration role: exposes tuning-sensitive MMC phase clocks so MMC drivers can select sampling points while remaining robust to later clock-rate changes.
- Risks: fine delay uses a fixed 60 ps assumption even though comment says hardware range is 44–77 ps, so computed degrees are approximate. `cached_phase` is not initialized in this file before notifier registration, making its first use dependent on allocator contents unless set elsewhere by caller behavior.
- Study notes: notifier only actively restores phase when the new rate is lower than the old rate; rate increases are intentionally ignored.

## `sources/bpf-next/drivers/clk/rockchip/clk-muxgrf.c`
- Purpose: regmap-backed mux clock for parent selection controlled through GRF rather than the main CRU.
- Important symbols: `struct rockchip_muxgrf_clock`; `rockchip_muxgrf_get_parent()`, `rockchip_muxgrf_set_parent()`, `rockchip_muxgrf_clk_ops`; registration helper `rockchip_clk_register_muxgrf()`.
- Dependencies/config: regmap, generic mux semantics, optional `CLK_MUX_HIWORD_MASK`.
- Integration role: reusable helper for GRF-controlled parent selectors, parallel to `clk-gate-grf.c`.
- Risks: `get_parent()` ignores `regmap_read()` errors. This helper uses raw index values and does not support mux tables.
- Study notes: rate selection delegates to standard `__clk_mux_determine_rate`, so only storage/backend access is custom.

## `sources/bpf-next/drivers/clk/rockchip/clk-pll.c`
- Purpose: major Rockchip PLL framework implementing multiple PLL generations/types (`rk3036`, `rk3066`, `rk3328`, `rk3399`, `rk3588`, `rk3588_core`, `rk3588_ddr`) with recalc, rate selection, power control, locking, and composite mux-on-top registration.
- Important symbols: `struct rockchip_clk_pll`; common table lookup `rockchip_get_pll_settings()` and `rockchip_pll_determine_rate()`; type-specific parameter readers/setters like `rockchip_rk3036_pll_get_params()`, `rockchip_rk3066_pll_set_params()`, `rockchip_rk3399_pll_set_params()`, `rockchip_rk3588_pll_set_params()`; final registration entrypoint `rockchip_clk_register_pll()`.
- Dependencies/config: Linux CCF, regmap polling for some families, MMIO polling for others, Rockchip provider context from `clk.h`, and per-SoC PLL rate tables.
- Integration role: shared PLL backend used by Rockchip SoC clock-tree files. It typically creates two clocks: a hidden actual PLL (`pll_<name>`) and a visible mux clock (`name`) that switches between slow/normal/deep parents around PLL changes.
- Risks: type-specific behavior is complex and partly inconsistent by family. Several setters recursively call themselves to restore old params on failure. `rockchip_clk_register_pll()` assumes parent ordering conventions and hardcodes visible-parent layout (`xin24m`, pll-output, `xin32k`). Correctness depends heavily on accurate rate tables and mode register metadata.
- Study notes: the visible exported clock is usually the mux, not the raw PLL. Understanding that indirection is key when tracing rate changes or parent selection in Rockchip clock trees.
