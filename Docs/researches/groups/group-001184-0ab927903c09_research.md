## `sources/bpf-next/drivers/clk/sprd/ums512-clk.c`
- Purpose: full Unisoc UMS512 clock tree description for the common clock framework; it models fixed-factor roots, PLL gates/PLLs, mux/div/composite clocks, and many gate domains, then binds them to DT compatibles via `sprd_ums512_clk_ids`.
- Important symbols/configuration: `UMS512_MUX_FLAG` forces no-cache/no-reparent behavior for muxes; `*_desc` objects package each register block; `clk_hw_onecell_data` tables map dt-binding IDs to `clk_hw`; PLL parameterization is encoded in `itable*` arrays and `clk_bit_field f_*[]`; probe path is just `sprd_clk_regmap_init()` then `sprd_clk_probe()`.
- Dependencies/integration: relies on Spreadtrum helper macros/types from `common.h`, `pll.h`, `gate.h`, `mux.h`, `div.h`, `composite.h`, plus `dt-bindings/clock/sprd,ums512-clk.h`; integration is entirely DT-compatible driven, one platform driver serving many MMIO blocks.
- Risks/study notes: this is data-heavy and correctness depends on register offsets/bitfields matching silicon exactly; many clocks are marked `CLK_IGNORE_UNUSED` because firmware/HW DVFS or coprocessors also control them, so accidental gating is a real system risk; there is little runtime logic beyond registration, so review should focus on parent chains, ID table completeness, and whether critical clocks are intentionally ungateable.

## `sources/bpf-next/drivers/clk/st/Makefile`
- Purpose: builds the ST clock generator support objects.
- Important symbols/configuration: `obj-y += clkgen-mux.o clkgen-pll.o clkgen-fsyn.o clk-flexgen.o` means these are always linked when this directory is enabled.
- Dependencies/integration: establishes that mux/PLL/fsynth/flexgen pieces are split but intended to work together.
- Risks/study notes: no Kconfig gating here; selection happens at higher-level build logic.

## `sources/bpf-next/drivers/clk/st/clk-flexgen.c`
- Purpose: implements ST “flexgen” clocks as composite crossbar + predivider gate/divider + final gate/divider, with optional async/sync control mode.
- Important symbols/configuration: `struct flexgen`, `flexgen_ops`, `clk_register_flexgen()`, and `st_of_flexgen_setup()` are the core path; `clk_best_div()` and `flexgen_set_rate()` encode divider strategy, preferring `fdiv` for divisors `<= 64`.
- Dependencies/integration: uses generic `clk_mux_ops`, `clk_gate_ops`, `clk_divider_ops`; compatible-specific `clkgen_data` tables provide flags, mode, and optional hardcoded output names/critical flags.
- Risks/study notes: registration allocates per-output state and leaves provider lifetime to DT init; error cleanup is partial but acceptable for early boot registration; control-mode handling directly twiddles the sync gate register before divisor programming, so hardware semantics of that bit are critical.

## `sources/bpf-next/drivers/clk/st/clkgen-fsyn.c`
- Purpose: supports ST quad-channel frequency synthesizers, exposing both the internal PLL/VCO and per-channel digital fsynth outputs.
- Important symbols/configuration: `struct clkgen_quadfs_data` describes register layout/polarities; `st_fs660c32_*` instances cover multiple SoC variants; `st_clk_register_quadfs_pll()` and `st_clk_register_quadfs_fsynth()` create the clocks; rate math lives in `clk_fs660c32_*` helpers and `quadfs_*` ops.
- Dependencies/integration: depends on `clkgen.h` field access macros and DT `CLK_OF_DECLARE()` init; each node registers a PLL clock named `"%pOFn.pll"` plus up to four output clocks from either static tables or `clock-output-names`.
- Risks/study notes: rate search is heuristic/brute-force over `sdiv/mdiv/pe`; enable paths assume cached parameters are restored after suspend or parent-off cases; lock/standby/reset polarity fields are variant-specific and easy to misdescribe.

## `sources/bpf-next/drivers/clk/st/clkgen-mux.c`
- Purpose: tiny DT-init driver for ST clockgen mux blocks.
- Important symbols/configuration: `struct clkgen_mux_data`, `stih407_a9_mux_data`, `clkgen_mux_get_parents()`, and `st_of_clkgen_mux_setup()`; muxes are registered with `CLK_SET_RATE_PARENT`.
- Dependencies/integration: uses `clkgen_a9_lock` from `clkgen-pll.c` via `clkgen.h`; registration is via `CLK_OF_DECLARE()` for `st,stih407-clkgen-a9-mux`.
- Risks/study notes: only one hardcoded mux description is visible here, so extensibility is limited; fallback to parent-node `reg` preserves old DT layouts.

## `sources/bpf-next/drivers/clk/st/clkgen-pll.c`
- Purpose: implements ST PLL clock blocks and their ODF outputs for several STiH variants, including programmable A9 PLLs.
- Important symbols/configuration: `struct clkgen_pll_data` describes each PLL register map; `clkgen_pll_register()` registers the PLL proper, `clkgen_odf_register()` builds composite ODF outputs; rate math is split between PLL3200 C32 and PLL4600 C28 helpers; `clkgen_c32_pll_setup()` is the DT assembly path.
- Dependencies/integration: uses `clkgen.h` access macros and `readl_relaxed_poll_timeout()` for lock wait; exports only `clkgen_a9_lock`, with all device hookup done by `CLK_OF_DECLARE()` compatibles.
- Risks/study notes: programming disables PLL, writes fields, then reenables, so any consumer without proper parent fallback can glitch; `clkgen_c32_pll_setup()` incorrectly `kfree(pll_name)` on error even though `pll_name` is owned by the registered clk name, which is suspicious in visible code; correctness hinges on analog limits encoded in the parameter search.

## `sources/bpf-next/drivers/clk/st/clkgen.h`
- Purpose: shared low-level register-field helpers for ST clockgen drivers.
- Important symbols/configuration: `struct clkgen_field`, `CLKGEN_FIELD()`, `clkgen_read()`, `clkgen_write()`, `CLKGEN_READ`, and `CLKGEN_WRITE`.
- Dependencies/integration: all ST clockgen drivers consume these macros for typed field access; `extern spinlock_t clkgen_a9_lock` links to `clkgen-pll.c`.
- Risks/study notes: `clkgen_write()` does unlocked read-modify-write, so callers must provide locking when concurrent access matters.

## `sources/bpf-next/drivers/clk/starfive/Kconfig`
- Purpose: build-time feature selection for StarFive clock drivers.
- Important symbols/configuration: base hidden symbol `CLK_STARFIVE_JH71X0`; separate options for JH7100, JH7100 audio, JH7110 PLL/sys/aon/stg/isp/vout; JH7110 SYS selects AUX bus, reset support, and PLL support.
- Dependencies/integration: encodes subsystem split between top-level sys/pll and domain-specific CRGs.
- Risks/study notes: `bool` vs `tristate` matters: sys/pll are builtin-style core pieces, while some domain drivers can be modules.

## `sources/bpf-next/drivers/clk/starfive/Makefile`
- Purpose: object list for StarFive clock drivers.
- Important symbols/configuration: common core `clk-starfive-jh71x0.o` is built when `CONFIG_CLK_STARFIVE_JH71X0`; SoC/domain objects map directly to Kconfig symbols.
- Dependencies/integration: reflects shared-core plus per-controller driver structure.
- Risks/study notes: none beyond standard config/object mapping.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7100-audio.c`
- Purpose: JH7100 audio-domain clock controller driver using the generic JH71x0 register format.
- Important symbols/configuration: `jh7100_audclk_data[]` defines all clocks with `JH71X0_*` macros; probe allocates `jh71x0_clk_priv`, resolves internal vs external parents, then registers each `clk_hw`.
- Dependencies/integration: depends on `dt-bindings/clock/starfive-jh7100-audio.h` IDs and `clk-starfive-jh71x0.h` generic ops; provider is registered with `devm_of_clk_add_hw_provider()`.
- Risks/study notes: parent resolution for some external IDs is explicit but incomplete by design; any dt-binding mismatch breaks the table-driven registration silently at probe time.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7100.c`
- Purpose: main JH7100 clock generator driver.
- Important symbols/configuration: `jh7100_clk_data[]` is a large static clock topology; `jh7100_clk_get()` serves both table clocks and three synthetic PLL outputs; probe registers fixed-factor placeholders for PLL0/1/2 and then the table clocks.
- Dependencies/integration: ties together many external firmware clock names (`osc_sys`, `osc_aud`, GMAC refs) with internal clocks; built in via `builtin_platform_driver_probe()`.
- Risks/study notes: PLL outputs are modeled as fixed factors only in visible code, so no dynamic PLL reprogramming exists here; because parent links are assembled by index, table ordering is ABI-like.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-aon.c`
- Purpose: JH7110 always-on clock/reset controller for low-power domains like GMAC0, OTPC, and RTC.
- Important symbols/configuration: `jh7110_aonclk_data[]` defines local div/mux/gate clocks; probe registers clocks, adds an OF provider, then calls `jh7110_reset_controller_register(priv, "rst-aon", 1)`.
- Dependencies/integration: depends on generic JH71x0 core and shared JH7110 reset-registration helper.
- Risks/study notes: reset controller creation is coupled to successful clock registration; external parent naming must match DT exactly for GMAC/RTC paths.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-isp.c`
- Purpose: JH7110 ISP-domain clock driver with runtime PM and reset handling.
- Important symbols/configuration: `jh7110_ispclk_data[]` models local clocks; `jh7110_isp_top_clks[]` bulk-acquires upstream sys clocks; probe enables runtime PM/power, deasserts shared resets, registers clocks, then exposes reset controller `rst-isp`.
- Dependencies/integration: consumes top clocks from SYSCRG by name, uses PM runtime, shared reset controls, and generic `jh71x0_clk_get`.
- Risks/study notes: error path manually drops runtime PM state; clocks are only meaningful while the power domain is on, so suspend/resume correctness depends on `clk_bulk_*` and PM callbacks.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-pll.c`
- Purpose: programmable PLL driver for JH7110, exposing three PLL outputs backed by syscon/regmap state and preset frequency tables.
- Important symbols/configuration: `struct jh7110_pll_preset`, `jh7110_plls[]`, `jh7110_pll_recalc_rate()`, `jh7110_pll_determine_rate()`, and `jh7110_pll_set_rate()`; debugfs optionally exposes raw register-derived state.
- Dependencies/integration: reads parent syscon via `syscon_node_to_regmap(priv->dev->of_node->parent)`; provider returns `pll[idx]` by dt-binding index.
- Risks/study notes: visible `recalc_rate()` logic appears inverted for integer vs fractional mode (`dacpd/dsmpd` cases), which is worth auditing carefully; `set_rate()` only supports exact preset matches and assumes a 24 MHz parent, so DT/board clock mismatches disable programmability.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-stg.c`
- Purpose: JH7110 system-top-group clock/reset controller covering USB, PCIe, security, matrix, E24, and DMA1P-related clocks.
- Important symbols/configuration: `jh7110_stgclk_data[]` contains mostly gates plus a few dividers/muxes; probe is standard generic JH71x0 table registration followed by `rst-stg` auxiliary reset registration.
- Dependencies/integration: many parents are imported from SYSCRG or other top-level clocks by firmware names.
- Risks/study notes: several clocks are marked `CLK_IS_CRITICAL` to preserve interconnect liveness; naming arrays for external parents are positional, so index drift would be dangerous.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-sys.c`
- Purpose: central JH7110 system clock controller plus shared reset auxiliary-device plumbing.
- Important symbols/configuration: `jh7110_sysclk_data[]` is the main topology; `jh7110_reset_controller_register()` builds auxiliary reset devices; `jh7110_pll0_clk_notifier_cb()` temporarily switches `cpu_root` to `osc` before PLL0 rate changes; probe optionally uses real PLL providers or fixed-factor fallbacks.
- Dependencies/integration: depends on JH7110 PLL provider if present, generic JH71x0 ops, auxiliary bus, and reset driver side using the exported auxiliary devices.
- Risks/study notes: the PLL notifier is a key integration safeguard for CPU stability during PLL0 changes; probe mixes `clk_get()`/provider fallback paths, so ownership/lifetime of `pllclk` and `original_clk` deserves review; this file is the integration hub for ISP/VOUT/STG/AON external parent names.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-vout.c`
- Purpose: JH7110 video-output domain clock driver with runtime PM and shared reset handling.
- Important symbols/configuration: `jh7110_voutclk_data[]` covers display controller, DSI, DPHY, and HDMI-related clocks; `jh7110_vout_top_clks[]` bulk-acquires upstream source clocks; probe powers the domain, deasserts top reset, registers clocks, then exports `rst-vo`.
- Dependencies/integration: imports top clocks from SYSCRG and uses the same generic JH71x0 registration pattern as ISP.
- Risks/study notes: runtime PM is mandatory to make MMIO and resets valid; external parent name table must stay aligned with `JH7110_VOUTCLK_*` constants.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110.h`
- Purpose: small shared header for JH7110-specific clock domain drivers.
- Important symbols/configuration: `struct jh7110_top_sysclk` and `jh7110_reset_controller_register()`.
- Dependencies/integration: included by SYS/AON/ISP/VOUT/STG drivers to share top-clock bulk state and reset auxiliary-device registration.
- Risks/study notes: minimal surface; most behavior lives in `clk-starfive-jh7110-sys.c`.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh71x0.c`
- Purpose: generic StarFive JH71x0 clock primitive implementation used by multiple SoC/domain drivers.
- Important symbols/configuration: per-register clock state lives in `struct jh71x0_clk`; ops implement gate/div/fractional-div/mux/mux+div/inverter combinations; `starfive_jh71x0_clk_ops()` selects the correct `clk_ops` from encoded `max` bits; `jh71x0_clk_get()` is the common provider callback.
- Dependencies/integration: relies on the register encoding contract defined in `clk-starfive-jh71x0.h`; all JH7100/JH7110 table-driven drivers use this file as their execution engine.
- Risks/study notes: register writes are protected by one per-controller `rmw_lock`, which avoids torn updates but serializes all set_rate/set_parent/enable operations; rate determination logic intentionally clamps to min/max, so reviewers should check callers that depend on exact requested rates.

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh71x0.h`
- Purpose: generic data-model/macro header for StarFive JH71x0 clock tables.
- Important symbols/configuration: register bit definitions (`JH71X0_CLK_ENABLE`, mux/div/fraction fields), fractional divider limits, `struct jh71x0_clk_data`, macro constructors `JH71X0_GATE`, `__DIV`, `GDIV`, `FDIV`, `__MUX`, `GMUX`, `MDIV`, `__GMD`, `__INV`, plus runtime structs `jh71x0_clk` and `jh71x0_clk_priv`.
- Dependencies/integration: table macros are the DSL used by all StarFive clock drivers in this subset.
- Risks/study notes: the `max` field is overloaded as both capability bitmap and divider bound; understanding `starfive_jh71x0_clk_ops()` requires reading these encodings together.

## `sources/bpf-next/drivers/clk/stm32/Kconfig`
- Purpose: Kconfig menu for STM32MP common clock support.
- Important symbols/configuration: top-level `COMMON_CLK_STM32MP` selects reset support; per-family bools for MP13x/15x/21x/25x determine which clock/reset object files are built.
- Dependencies/integration: scoped under STM32 architecture or `COMPILE_TEST`; MP21 defaults to `y`, others mostly to `ARCH_STM32`.
- Risks/study notes: no implementation here, just build-time enablement.

## `sources/bpf-next/drivers/clk/stm32/Makefile`
- Purpose: object mapping for STM32 clock/reset drivers.
- Important symbols/configuration: each `CONFIG_COMMON_CLK_STM32MP*` selects the corresponding SoC clock object plus shared `clk-stm32-core.o` and/or `reset-stm32.o`.
- Dependencies/integration: highlights that STM32 clock and reset support are built together for most families.
- Risks/study notes: none beyond standard Kbuild composition.
