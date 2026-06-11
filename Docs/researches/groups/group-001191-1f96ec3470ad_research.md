## `sources/bpf-next/drivers/clk/tegra/clk-sdmmc-mux.c`
- Purpose: implements a Tegra SDMMC clock that combines parent muxing, fractional divider behavior, and delegated gate control in one `clk_ops`.
- Important symbols: `DIV_MASK` uses bits 7:0, `MUX_SHIFT` is 29, `SDMMC_MUL` is `2`. Parent selection is encoded through two lookup tables, `mux_lj_idx` and `mux_non_lj_idx`, chosen by whether the divider field is zero.
- Core behavior: `clk_sdmmc_mux_get_parent()` decodes the hardware mux value back to a logical parent index; `set_parent()` re-encodes it; `recalc_rate()` computes `parent_rate * 2 / (div + 2)` with rounding; `determine_rate()` and `set_rate()` use `div_frac_get()` and `TEGRA_DIVIDER_ROUND_UP`.
- Dependencies/integration: uses common clock framework APIs plus Tegra helpers from `clk.h` such as `to_clk_sdmmc_mux()`, `get_reg_bank()`, `tegra_clk_periph_gate_ops`, `periph_clk_enb_refcnt`, and `fence_udelay()`. Registered via `tegra_clk_register_sdmmc_mux_div()`.
- Risks: mux encoding depends on divider state, so parent interpretation changes when `div == 0`; `set_rate()` rewrites the whole register from derived fields rather than preserving unrelated bits; unexpected selector values trigger `WARN`.
- Study notes: this is a hardware-specific variant of a mux/divider clock, not a generic mux. The “low-jitter vs non-low-jitter” parent table split is the key detail.

## `sources/bpf-next/drivers/clk/tegra/clk-super.c`
- Purpose: generic Tegra “super clock” support for clocks whose parent selection depends on run/idle state and may include an attached fractional divider.
- Important symbols: `SUPER_STATE_*`, `SUPER_STATE_MASK`, `SUPER_LP_DIV2_BYPASS`, `TEGRA_DIVIDER_2`, `TEGRA210_CPU_CLK`, and hard-coded CPU PLLP source IDs `CCLK_SRC_PLLP_OUT0/OUT4`.
- Core behavior: `clk_super_get_parent()` reads the active state slot and decodes the source; `clk_super_set_parent()` updates the active slot, handles the PLLX direct vs `/2` bypass bit, and optionally enables/disables Tegra210 PLLP CPU branches around source changes.
- Divider path: `tegra_clk_super_ops` wraps a mux plus `frac_div` block at `reg + 4`; `determine_rate()`, `recalc_rate()`, `set_rate()`, and `restore_context()` delegate to `super->div_ops`.
- Dependencies/integration: depends on `struct tegra_clk_super_mux`, `tegra_clk_frac_div_ops`, `tegra_clk_dev_register()`, and `tegra_clk_set_pllp_out_cpu()`. `tegra_clk_register_super_mux()` creates mux-only clocks; `tegra_clk_register_super_clk()` creates mux+divider clocks.
- Risks: `BUG_ON()` if the hardware state is not `RUN` or `IDLE`; the div2/pllx path rejects transitions when already on PLLX/div2; parent changes are tightly coupled to hardware semantics and small timing delays (`udelay(2)`).
- Study notes: this file is the reusable foundation that later CPU-specific code wraps rather than duplicating state-machine logic.

## `sources/bpf-next/drivers/clk/tegra/clk-tegra-audio.c`
- Purpose: builds Tegra audio-related clocks: PLLA-based audio PLLs, sync-source clocks, audio sync mux+gate pairs, and “2x/doubler” audio clocks.
- Important symbols/configuration: register offsets like `AUDIO_SYNC_CLK_I2S*`, `AUDIO_SYNC_DOUBLER`, `PLLA_OUT`; descriptor tables `sync_source_clks`, `audio_clks`, `dmic_clks`, `audio2x_clks`; mux parent lists `mux_audio_sync_clk` and `mux_dmic_sync_clk`.
- Core behavior: `tegra_audio_clk_init()` registers audio PLLs from `struct tegra_audio_clk_info`, then `pll_a_out0`, then software sync sources, then per-audio mux/gate clocks via `tegra_audio_sync_clk_init()`, and finally fixed-factor 2x clocks feeding dividers and periph gates.
- Dependencies/integration: uses Tegra DT-ID lookup (`tegra_lookup_dt_id()`), Tegra PLL/divider/periph helpers, and Linux CCF primitives (`clk_register_mux`, `clk_register_gate`, `clk_register_fixed_factor`).
- Risks: DMIC sync registers are forcibly initialized with `writel_relaxed(1, ...)` to ensure a valid parent before registration; missing DT IDs silently skip clock registration; ordering matters because later registrations reference names created earlier.
- Study notes: the file is mostly declarative data plus one orchestrating init function. Audio clock topology is name-based, so consistency of string parents is critical.

## `sources/bpf-next/drivers/clk/tegra/clk-tegra-fixed.c`
- Purpose: initializes fixed-rate/fixed-factor root clocks derived from the oscillator and restores oscillator control state on resume.
- Important symbols: `OSC_CTRL`, `OSC_CTRL_OSC_FREQ_SHIFT`, `OSC_CTRL_PLL_REF_DIV_SHIFT`, `OSC_CTRL_MASK`, and saved context `osc_ctrl_ctx`.
- Core behavior: `tegra_osc_clk_init()` reads `OSC_CTRL`, resolves the input oscillator frequency from `input_freqs[]`, registers `osc`, `osc_div2`, `osc_div4`, `clk_m`, and `pll_ref`, and optionally returns `osc_freq` and `pll_ref_freq`.
- Dependencies/integration: uses DT-ID mapping through `tegra_lookup_dt_id()` and standard fixed-rate/fixed-factor CCF registration.
- Risks: invalid oscillator index or zero input frequency causes `WARN_ON` and `-EINVAL`; registration exits early if specific DT IDs are absent, so downstream clocks may depend on platform tables being accurate.
- Study notes: `tegra_clk_osc_resume()` rewrites only masked oscillator-control bits, preserving unrelated register state. This file is the base of the Tegra clock tree.

## `sources/bpf-next/drivers/clk/tegra/clk-tegra-periph.c`
- Purpose: defines the large catalog of Tegra peripheral clocks and the generic init path that registers mux/divider/gate variants from table data.
- Important symbols/configuration: hundreds of `CLK_SOURCE_*` offsets, many clock-construction macros (`MUX`, `MUX8`, `INT`, `UART`, `I2C`, `XUSB`, `AUDIO`, `NODIV`, `GATE`, `DIV8`), parent-name arrays plus optional hardware index maps, and initialization arrays `periph_clks`, `gate_clks`, `div_clks`, `pllp_out_clks`.
- Core behavior: `periph_clk_init()`, `gate_clk_init()`, and `div_clk_init()` walk their descriptor arrays, resolve DT IDs, compute bank data with `get_reg_bank()`, and register clocks through Tegra helper functions. `init_pllp()` registers `pll_p`, its exported outputs, special CPU/HSIO/XUSB gates, and related dividers.
- Dependencies/integration: central consumer of `clk.h` abstractions like `TEGRA_INIT_DATA_TABLE`, `tegra_clk_register_periph_data()`, `tegra_clk_register_periph_gate()`, `tegra_clk_register_divider()`, `tegra_clk_register_pll_out()`, and `periph_clk_enb_refcnt`.
- Risks: the file is heavily data-driven, so parent order and `_idx` mappings must match hardware encodings exactly; many clocks share gate numbers or parent names across SoC revisions; silent `continue` on missing DT IDs/banks can hide registration gaps.
- Study notes: most SoC-specific CAR files reuse this file by supplying the SoC’s `tegra_clk` presence table and `pll_p` parameters. This is the main peripheral-clock template layer.

## `sources/bpf-next/drivers/clk/tegra/clk-tegra-super-cclk.c`
- Purpose: CPU-clock-specific wrapper around the generic super-clock logic, adding Tegra CPU-parent policy and PLLX rate-change handling.
- Important symbols: logical parent indices `PLLP_INDEX = 4`, `PLLX_INDEX = 8`, `SUPER_CDIV_ENB`, `TSENSOR_SLOWDOWN`, globals `cclk_super` and `cclk_on_pllx`.
- Core behavior: thin wrappers reuse `tegra_clk_super_ops` for parent/rate operations. `cclk_super_recalc_rate()` additionally halves the effective rate if thermal slowdown is active and, for PLLX parent, bypasses the generic divider path. `cclk_super_determine_rate()` prefers PLLP for rates it can satisfy, otherwise rounds against PLLX.
- Integration role: `tegra_clk_register_super_cclk()` creates the CCLK object and disables the hardware skipper/div2 block by clearing `SUPER_CDIV_ENB`. `tegra_cclk_pre_pllx_rate_change()` and `tegra_cclk_post_pllx_rate_change()` temporarily move CPU off PLLX during PLLX retuning.
- Dependencies: built on `struct tegra_clk_super_mux`, `tegra_clk_super_ops`, and `tegra_clk_frac_div_ops`.
- Risks: singleton design (`cclk_super`) only supports one registered CCLK; hard-coded parent indices must match the parent list supplied by callers; thermal slowdown is only modeled as `/2`.
- Study notes: this file encodes policy, not just register plumbing. The main policy is “use PLLP when possible to save power, use PLLX only when necessary.”

## `sources/bpf-next/drivers/clk/tegra/clk-tegra-super-gen4.c`
- Purpose: SoC-generation-specific initialization for system and CPU “super clocks” on Tegra gen4/gen5-style hardware.
- Important symbols/configuration: `enum tegra_super_gen`, `struct tegra_super_gen_info`, parent lists for `sclk`, `cclk_g`, and `cclk_lp`, plus key register offsets like `CCLKG_BURST_POLICY`, `CCLKLP_BURST_POLICY`, `SCLK_BURST_POLICY`, `SYSTEM_CLK_RATE`, and `SCLK_DIVIDER`.
- Core behavior: `tegra_sclk_init()` registers either an explicit `sclk_mux` plus divider or a combined super mux, then builds `hclk` and `pclk` divider+gate chains. `tegra_super_clk_init()` registers `cclk_g`, `cclk_lp`, and optionally `pll_x`/`pll_x_out0`.
- Dependencies/integration: uses `tegra_clk_register_super_mux()`, Linux divider/gate registration, and Tegra PLL helpers (`tegra_clk_register_pllxc`, `tegra_clk_register_pllc_tegra210`). Wrapper entry points `tegra_super_clk_gen4_init()` and `_gen5_init()` select the parent topology.
- Risks: behavior is compile-time gated by `CONFIG_ARCH_TEGRA_*`; gen5 and gen4 differ in parent lists and flags, especially `TEGRA210_CPU_CLK` and `TEGRA_DIVIDER_2`; missing DT IDs short-circuit registration of optional clocks.
- Study notes: this file is an initialization matrix for shared super-clock hardware generations rather than a reusable clock type.

## `sources/bpf-next/drivers/clk/tegra/clk-tegra114.c`
- Purpose: full Tegra114 CAR clock driver: oscillator setup, PLL definitions, peripheral/audio/super-clock registration, reset hooks, CPU clock save/restore, and exported CPU trim helpers.
- Important symbols/configuration: large sets of CAR/PMC register offsets, PLL parameter tables (`pll_*_params`, frequency tables, divider maps), `tegra114_clks[]` presence/DT-ID map, `devclks[]`, audio PLL list `tegra114_audio_plls`, and `init_table[]`.
- Integration flow: `tegra114_clock_init()` maps CAR/PMC, allocates the clock table via `tegra_clk_init()`, initializes oscillator/fixed/PLL/peripheral/audio/super clocks, installs special reset callbacks, registers OF/devclk providers, and exposes `tegra114_clock_apply_init_table()` through `tegra_clk_apply_init_table`.
- CPU/PMC extras: provides CPU reset wait hooks, suspend/resume save of `CSITE` and `CCLKG` state, and trim-control exports (`tegra114_clock_tune_cpu_trimmers_*`) plus DFLL DVCO reset handling.
- Dependencies: heavily depends on helpers from `clk.h`, DT binding enums from `tegra114-car.h`, and generic init code from other files in this subset (`tegra_osc_clk_init`, `tegra_audio_clk_init`, `tegra_super_clk_gen4_init`, `tegra_periph_clk_init`).
- Risks: registration order is strict because later clocks depend on earlier names; many clocks are selected by `present` flags in `tegra114_clks[]`; several helper functions directly poke hardware and assume `clk_base` is globally initialized.
- Study notes: this is the SoC composition file. The reusable logic lives elsewhere; this file binds it to Tegra114 register layout, DT IDs, and boot-time defaults.

## `sources/bpf-next/drivers/clk/tegra/clk-tegra124-dfll-fcpu.c`
- Purpose: platform driver that builds CPU OPP/CVB data for DFLL-controlled CPU clocks on Tegra114/124/210 and registers the DFLL device.
- Important symbols/configuration: `struct dfll_fcpu_data`, per-SoC `cpu_max_freq_table[]`, large `cvb_table` arrays/macros describing voltage-frequency curves and DFLL tuning (`tune0_low`, `tune0_high`, `tune1`, `tune_high_min_millivolts`), and OF match table `tegra124_dfll_fcpu_of_match`.
- Core behavior: `tegra124_dfll_fcpu_probe()` selects SoC data from DT match, reads CPU process/speedo info from `tegra_sku_info`, obtains regulator/PWM alignment, computes `soc->max_freq`, adds an OPP table with `tegra_cvb_add_opp_table()`, and registers DFLL control via `tegra_dfll_register()`.
- Dependencies/integration: depends on DFLL support (`clk-dfll.h`), CVB/OPP generation (`cvb.h`), regulator APIs, CPU device lookup, and SoC fuse-derived SKU info.
- Risks: failure paths are sensitive because OPP tables must be removed if DFLL registration fails; speedo IDs outside the table reject the device; correctness relies on large static data tables rather than executable logic.
- Study notes: most of the file is silicon characterization data. The probe/remove path is small; the substantive content is the encoded voltage/frequency policy per speedo/process bin.

## `sources/bpf-next/drivers/clk/tegra/clk-tegra124-emc.c`
- Purpose: Tegra124 EMC clock driver that switches among pre-described EMC timings while coordinating with the external memory controller.
- Important symbols/configuration: `CLK_SOURCE_EMC` bitfield macros, parent name list `emc_parent_clk_names[]`, source-class mapping `emc_parent_clk_sources[]`, `struct emc_timing`, and `struct tegra_clk_emc`.
- Core behavior: `determine_rate()` selects a timing entry for the current RAM code, rounding upward if possible; `set_rate()` finds the matching timing and may route through a “backup timing” if parent source class stays the same but parent rate changes; `emc_set_timing()` changes parent rate, enables parent, calls `prepare_timing_change()`, writes CAR mux/divider, calls `complete_timing_change()`, reparents the CCF clock, and disables the previous parent.
- Dependencies/integration: consumes timing tables from DT child nodes (`clock-frequency`, `nvidia,parent-clock-frequency`, `emc-parent`, `nvidia,ram-code`) and callbacks supplied later by the external EMC driver via `tegra124_clk_set_emc_callbacks()`.
- Risks: this clock cannot function fully until the external EMC driver supplies callbacks; timing data is RAM-code-specific and only sorted per RAM-code block; backup-timing selection assumes another timing exists with a different source class.
- Study notes: unlike simple divider clocks, EMC rate changes are coordinated memory-timing transitions. The file bridges the clock framework with memory-controller timing management.

## `sources/bpf-next/drivers/clk/tegra/clk-tegra124.c`
- Purpose: full Tegra124/Tegra132 CAR clock driver, assembling reusable clock components into SoC-specific registration and boot configuration.
- Important symbols/configuration: CAR/PMC register offsets, many PLL parameter/frequency tables (`pll_x`, `pll_c`, `pll_c2`, `pll_c3`, `pll_c4`, `pll_m`, `pll_e`, `pll_re`, `pll_p`, `pll_a`, `pll_d`, `pll_d2`, `pll_dp`, `pll_u`), `tegra124_clks[]` DT/presence table, `devclks[]`, common and SoC-specific init tables, and small extra periph descriptors for `sor0`/`sor0_out`.
- Integration flow: `tegra124_132_clock_init_pre()` maps CAR/PMC, allocates clock storage, initializes oscillator, fixed clocks, PLLs, periphs, and audio clocks. `tegra124_132_clock_init_post()` adds super clocks, resets, EMC clock/provider, devclks, and CPU CAR ops. `tegra124_clock_init()` and `tegra132_clock_init()` differ mainly in init table selection and disabling CPU-cluster clocks on Tegra132.
- Dependencies: reuses common helper files in this subset (`clk-tegra-fixed.c`, `clk-tegra-periph.c`, `clk-tegra-audio.c`, `clk-tegra-super-gen4.c`, `clk-tegra124-emc.c`) plus `clk.h` helpers and DT binding enums.
- Risks: Tegra124 and Tegra132 share the same file but diverge in clock presence and init policy; the custom OF provider defers `TEGRA124_CLK_EMC` until EMC callbacks are available; direct hardware writes enforce PLLD as DSI source for both DSIA/DSIB.
- Study notes: this is the main orchestration file for T124/T132. Read it alongside `clk-tegra124-emc.c` and `clk-tegra-periph.c` to understand how reusable building blocks become a SoC clock tree.

## `sources/bpf-next/drivers/clk/tegra/clk-tegra20-emc.c`
- Purpose: Tegra20-style EMC clock driver with simple mux/divider programming and a callback-based rate-rounding policy.
- Important symbols: EMC source/divider bit masks, `MC_EMC_SAME_FREQ`, `USE_PLLM_UD`, parent list `{"pll_m","pll_c","pll_p","clk_m"}`, and per-clock state `mc_same_freq` / `want_low_jitter`.
- Core behavior: `recalc_rate()` computes `ceil(parent_rate * 2 / (div + 2))`; `set_parent()`, `set_rate()`, and `set_rate_and_parent()` program source and divisor directly and optionally assert `USE_PLLM_UD` when using `pll_m` with divider zero in low-jitter mode. `determine_rate()` delegates policy to a platform callback `round_cb`, then finds a parent/divider pair that exactly reproduces the rounded EMC rate.
- Dependencies/integration: uses `div_frac_get()`, standard CCF registration, and exposes callback hooks through `tegra20_clk_set_emc_round_callback()` and `tegra20_clk_prepare_emc_mc_same_freq()`.
- Risks: the driver is unusable for rate selection until `round_cb` is installed; `determine_rate()` requires an exact representable result after callback rounding; `mc_same_freq` and low-jitter behavior are sideband state, not encoded in CCF rate constraints.
- Study notes: compared with Tegra124 EMC, this version is much simpler: no DT timing tables, no external EMC callback pair, and no staged timing transitions.
