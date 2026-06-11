## `sources/bpf-next/drivers/clk/clk-bm1880.c`
- Purpose: Bitmain BM1880 SoC clock controller driver; exposes PLL, divider, mux, gate, and composite clocks from two MMIO regions (`pll_base`, `sys_base`) to the common clock framework and DT consumers.
- Important symbols/config: large static clock description tables (`bm1880_pll_clks`, `bm1880_div_clks`, `bm1880_mux_clks`, `bm1880_gate_clks`, `bm1880_composite_clks`), custom PLL/divider ops (`bm1880_pll_ops`, `bm1880_clk_div_ops`), divider lookup tables `bm1880_div_table_[0-4]`, and `bm1880_clk_probe()` which maps resources, allocates `clk_hw_onecell_data`, registers every clock, then publishes `of_clk_hw_onecell_get`.
- Dependencies/integration/risk/study notes: depends on generic helpers from `clk-provider.h`, especially mux/gate/composite/divider registration; notable integration detail is reuse of generic composite registration while embedding a custom divider with fallback `initval` when bit 3 is clear. Risks include ignored return values in probe for all registration phases, hard-coded “critical/ignore-unused” policy based on limited hardware knowledge, and custom divider semantics (`BIT(3)` check, `ALLOW_ZERO|ONE_BASED`) that differ from generic divider assumptions.

## `sources/bpf-next/drivers/clk/clk-bulk.c`
- Purpose: common clock-framework helpers for acquiring, preparing, enabling, and releasing multiple clocks as a batch.
- Important symbols/config: `of_clk_bulk_get[_all]()`, `clk_bulk_get[_optional|_all]()`, `clk_bulk_prepare()/enable()`, and paired unwind helpers `clk_bulk_put()`, `clk_bulk_unprepare()`, `clk_bulk_disable()`. Error handling consistently rolls back previously acquired/prepared/enabled clocks.
- Dependencies/integration/risk/study notes: integrates with DT via `clock-names` and parent counting, and with device drivers through `struct clk_bulk_data`. Main risk is callers must preserve ordering assumptions because unwind paths are reverse-order only; optional clocks leave `clk == NULL`, so later users must tolerate NULL in bulk operations as framework APIs do.

## `sources/bpf-next/drivers/clk/clk-cdce706.c`
- Purpose: TI CDCE706 I2C clock-synthesizer driver modeling one input mux, three PLLs, six dividers, and six clock outputs as CCF clocks.
- Important symbols/config: register macros map the chip datasheet layout; `struct cdce706_hw_data` stores per-clock cached state (`parent`, `div`, `mul`, `mux`); ops sets are split by functional block (`cdce706_clkin_ops`, `cdce706_pll_ops`, `cdce706_divider_ops`, `cdce706_clkout_ops`); `cdce706_probe()` initializes regmap, reconstructs hardware state from registers, registers the clock tree, and exports outputs through `of_clk_cdce_get()`.
- Dependencies/integration/risk/study notes: depends on regmap, I2C SMBus byte-data capability, and `rational_best_approximation()` for rate selection. Risks include stateful cached `mul/div/parent` values that must remain aligned with hardware writes, a likely suspicious `cdce706_clkout_set_parent()` register update using `CDCE706_CLKOUT_ENABLE_MASK` instead of the documented divider-select mask, and best-rate search in divider ops that may be expensive but bounded.

## `sources/bpf-next/drivers/clk/clk-cdce925.c`
- Purpose: TI CDCE913/925/937/949 multi-PLL synthesizer driver; models chip variants with differing PLL/output counts and exposes PLLs plus output dividers as clocks.
- Important symbols/config: variant descriptor `struct clk_cdce925_chip_info`, PLL state in `struct clk_cdce925_pll`, output state in `struct clk_cdce925_output`, custom I2C/regmap bus because the chip uses unusual byte/block transfer framing, and probe-time DT configuration for per-PLL `clock-frequency` and spread-spectrum properties.
- Dependencies/integration/risk/study notes: integrates regulators (`vdd`, `vddout`), DT parent clock naming, and OF clock-provider lookup via output index. Risks include “first-come-first-serve” PLL allocation policy noted in the file header, rate-setting split between cached state and later `(un)prepare` register programming, and several hard-coded register addresses in output handling that are not abstracted by tables, making review and variant extension error-prone.

## `sources/bpf-next/drivers/clk/clk-clps711x.c`
- Purpose: early DT clock init for Cirrus CLPS711X/EP7209 platforms, deriving a fixed set of SoC clocks directly from syscon registers and publishing them as onecell clocks.
- Important symbols/config: `clps711x_clk_init_dt()` computes `f_pll`, `f_cpu`, `f_bus`, `f_tim`, `f_pwm`, `f_spi` from startup properties and hardware flags, configures timer mode bits in `SYSCON1`, then registers a mix of fixed-rate, divider-table, and fixed-factor clocks.
- Dependencies/integration/risk/study notes: uses `CLK_OF_DECLARE`, `of_iomap()`, raw MMIO, and `dt-bindings/clock/clps711x-clock.h`. Risks are heavy early-boot assumptions (`BUG_ON`, `WARN_ON`, no unwind on registration failures), direct timer reprogramming inside clock init, and dependence on a `startup-frequency` DT property when PLL multiplier sanity check fails.

## `sources/bpf-next/drivers/clk/clk-composite.c`
- Purpose: generic common-clock implementation for composite clocks that combine mux, rate-changing, and gate sub-blocks under one logical `clk_hw`.
- Important symbols/config: wrapper ops (`clk_composite_*`) delegate to component ops after rebinding child `hw->clk`; `__clk_hw_register_composite()` validates required callbacks, assembles a dynamic `struct clk_composite`, and exposes plain/devm registration and unregister helpers.
- Dependencies/integration/risk/study notes: this file is core infrastructure used by SoC drivers like `clk-bm1880.c` and `clk-fsl-sai.c`. Key risk points are subtle behavior in `clk_composite_determine_rate()` when both mux and rate ops exist, ordering heuristic in `set_rate_and_parent()` based on current recalculated rate, and ownership expectations: component `mux_hw/rate_hw/gate_hw` storage must outlive the composite.

## `sources/bpf-next/drivers/clk/clk-conf.c`
- Purpose: parses DT `assigned-clocks`, `assigned-clock-parents`, and `assigned-clock-rates{,-u64}` properties and applies default topology/rate configuration.
- Important symbols/config: `__set_clk_parents()` and `__set_clk_rates()` walk phandle arrays, resolve provider clocks via `of_clk_get_from_provider()`, then call `clk_set_parent()` or `clk_set_rate()`; `of_clk_set_defaults()` runs parent changes before rate changes.
- Dependencies/integration/risk/study notes: core OF/CCF glue used broadly during device init. Risks include partial application if one assignment later fails, early-return behavior when the node is also the supplier unless `clk_supplier=true`, and rate handling truncating `u64` to `unsigned long` on 32-bit builds.

## `sources/bpf-next/drivers/clk/clk-cs2000-cp.c`
- Purpose: Cirrus Logic CS2000 fractional-N clock synthesizer driver exposing a single programmable output clock derived from `clk_in` or `ref_clk`.
- Important symbols/config: `struct cs2000_priv` keeps two input clocks, regmap, mode flags (`dynamic_mode`, `lf_ratio`, `clk_skip`), and suspend/resume state; key helpers convert between output rate and chip ratio registers (`cs2000_rate_to_ratio()`, `cs2000_ratio_to_rate()`), select ratio mode, freeze/unfreeze configuration, and wait for PLL lock.
- Dependencies/integration/risk/study notes: integrates with OF properties (`cirrus,dynamic-mode`, `cirrus,aux-output-source`, `cirrus,clock-skip`), regmap/I2C, PM resume, and `of_clk_hw_simple_get`. Risks include only channel 0 being implemented despite multi-channel register layout, static-mode dependence on preloading a 1:1 ratio, and parent selection semantics where `get_parent()` reflects mode rather than a hardware mux.

## `sources/bpf-next/drivers/clk/clk-devres.c`
- Purpose: devres-managed wrappers for single-clock and bulk-clock acquisition, optional acquisition, prepare/enable lifetimes, and child-node lookup.
- Important symbols/config: central helper `__devm_clk_get()` pairs a `get` function with optional `init`/`exit` callbacks; bulk variants track `struct clk_bulk_devres`; public APIs include `devm_clk_get[_optional][_prepared|_enabled]`, `devm_clk_bulk_get*()`, `devm_clk_put()`, and `devm_get_clk_from_child()`.
- Dependencies/integration/risk/study notes: builds on clk core, bulk helpers from `clk-bulk.c`, and generic devres release matching. Risk is mostly lifetime discipline: `devm_clk_put()` depends on matching `devm_clk_release`, and optional-enabled-with-rate must undo both rate setup and prepare/enable via `devm_clk_put()` on failure.

## `sources/bpf-next/drivers/clk/clk-divider.c`
- Purpose: generic adjustable-divider clock implementation for CCF, including table-based, power-of-two, max-at-zero, even-integers, read-only, hiword-mask, and endianness variants.
- Important symbols/config: internal conversion helpers `_get_div/_get_val`, exported rate helpers `divider_recalc_rate()`, `divider_determine_rate()`, `divider_ro_determine_rate()`, `divider_get_val()`, public ops `clk_divider_ops` / `clk_divider_ro_ops`, and registration APIs `__clk_hw_register_divider()` plus devm/plain wrappers.
- Dependencies/integration/risk/study notes: this is shared infrastructure used by many drivers in this manifest. Study the rate-selection path `clk_divider_bestdiv()` closely: it handles `CLK_SET_RATE_PARENT`, closest-vs-up rounding, table constraints, and overflow avoidance; risks mostly come from callers mis-specifying flags/table semantics, which can silently change zero encoding or divider validity.

## `sources/bpf-next/drivers/clk/clk-en7523.c`
- Purpose: Airoha/EcoNet EN7523/EN7581/EN751221 clock and reset controller driver, mixing read-only fixed-rate clock derivation with PCIe control sequencing and reset-controller registration.
- Important symbols/config: `struct en_clk_desc` encodes base-rate selection and divider fields; SoC-specific clock description tables (`en7523_base_clks`, `en7581_base_clks`) and reset maps (`en7523_rst_map`, `en7581_rst_map`, `en751221_rst_map`) drive most behavior; `en7523_register_pcie_clk()` builds a custom gate-like clock with SoC-specific `pcie_ops`.
- Dependencies/integration/risk/study notes: depends on DT binding enums for clock/reset IDs, raw MMIO or syscon regmap reads, and reset-controller framework. Risks include rates being snapshots from boot configuration rather than mutable clocks, PCIe enable sequences being register-timing sensitive and SoC-specific, and `idx_map`-based reset translation requiring enum tables to stay exactly aligned with binding indices.

## `sources/bpf-next/drivers/clk/clk-ep93xx.c`
- Purpose: Cirrus EP93xx clock controller rewrite that reconstructs PLL/fixed clocks and implements several gate/divider/double-divider clocks over syscon/regmap state.
- Important symbols/config: `struct ep93xx_clk_priv` stores fixed and register-backed clocks, lock, regmap access helper, and auxiliary-device context; major pieces are PLL derivation in `ep93xx_plls_init()`, UART and DMA gate registration, mux+ddiv video/I2S clocks, and OF provider lookup in `of_clk_ep93xx_get()`.
- Dependencies/integration/risk/study notes: integrates through auxiliary bus (`soc_ep93xx.clk-ep93xx`), regmap plus raw MMIO writes via auxiliary lock helper, and DT clock indices from `cirrus,ep9301-syscon.h`. Risks are substantial: several `ret` values are overwritten without checks during probe, some init writes force-enable/reset divider state, the code mixes fixed clocks and custom clocks indexed across two namespaces, and comments admit missing IrDA handling.

## `sources/bpf-next/drivers/clk/clk-eyeq.c`
- Purpose: Mobileye EyeQ5/EyeQ6 family PLL/divider/fixed-factor driver for read-only clocks in the shared OLB block, with both early-boot and platform-driver registration paths plus optional auxiliary-device creation.
- Important symbols/config: PLL parsing is centralized in `eqc_pll_parse_registers()` which interprets integer/fractional mode, bypass, lock, and spread-spectrum accuracy; SoC data is fully table-driven via `struct eqc_match_data` / `eqc_early_match_data`; probe builds `clk_hw_onecell_data` and registers fixed-factor/divider descendants from parsed PLLs.
- Dependencies/integration/risk/study notes: depends on `readq()` access to 64-bit PLL register pairs, OF early init (`CLK_OF_DECLARE_DRIVER`), auxiliary bus helpers, and several DT binding header ID spaces. Main risks are split early/late providers with placeholder `ERR_PTR(-EPROBE_DEFER)` cells, read-only assumption for all clocks, and careful factor downshifting to preserve 32-bit fixed-factor storage; this is a good file to study for staged provider design.

## `sources/bpf-next/drivers/clk/clk-fixed-factor.c`
- Purpose: generic fixed-factor clock implementation and registration helpers, including accuracy propagation and OF support for `fixed-factor-clock`.
- Important symbols/config: ops are intentionally simple (`recalc_rate`, `determine_rate`, no-op `set_rate`, `recalc_accuracy`); `__clk_hw_register_fixed_factor()` is the shared constructor behind many plain/devm/fwname/index/parent-hw wrappers; OF setup reads `clock-div`, `clock-mult`, optional `clock-output-names`, then registers a provider.
- Dependencies/integration/risk/study notes: core infrastructure used by platform drivers and early OF clock setup. Risks are low; main study points are parent description variants (`parent_name`, `parent_hw`, `parent_data`) and the fixed-accuracy flag that stops accuracy inheritance.

## `sources/bpf-next/drivers/clk/clk-fixed-mmio.c`
- Purpose: tiny OF/platform driver that reads a frequency value from a mapped MMIO register and exposes it as a fixed-rate clock.
- Important symbols/config: `fixed_mmio_clk_setup()` maps resource 0, reads one `u32` with `readl()`, registers `clk_hw_register_fixed_rate()`, and publishes it via `of_clk_hw_simple_get`; both `CLK_OF_DECLARE` and runtime platform-driver paths are supported.
- Dependencies/integration/risk/study notes: depends only on MMIO and the fixed-rate clock core. Risk is that the single register is assumed to hold an already meaningful Hertz value with native endianness and no stabilization logic.

## `sources/bpf-next/drivers/clk/clk-fixed-rate.c`
- Purpose: generic fixed-rate clock implementation plus OF support for `fixed-clock`.
- Important symbols/config: `struct clk_fixed_rate` returns a constant frequency from `clk_fixed_rate_recalc_rate()` and either fixed accuracy or inherited parent accuracy from `clk_fixed_rate_recalc_accuracy()`; `__clk_hw_register_fixed_rate()` underpins all plain/devm/accuracy/fwname/index wrappers; OF path reads `clock-frequency` and optional `clock-accuracy`.
- Dependencies/integration/risk/study notes: foundational core API used by many SoC drivers and tests in this manifest. Risks are minimal; study focus is on registration variants and on the distinction between fixed rate with explicit accuracy vs parent-accuracy propagation flag.

## `sources/bpf-next/drivers/clk/clk-fixed-rate_test.c`
- Purpose: KUnit coverage for fixed-rate clock behavior, including direct registration, parent handling, accuracy handling, and DT/OF-based provider setup.
- Important symbols/config: helper resource wrappers (`clk_hw_register_fixed_rate_kunit()`, `clk_hw_unregister_fixed_rate_kunit()`), three suites (`clk_fixed_rate`, `clk_fixed_rate_parent`, `clk_fixed_rate_of`), and OF test probe plumbing using overlay data from `kunit_clk_fixed_rate_test`.
- Dependencies/integration/risk/study notes: depends on KUnit clk/of/platform helpers and the production fixed-rate implementation. Coverage is intentionally basic: it validates rate, accuracy, parent lookup, and OF registration, but not failure paths, devm wrappers, or parent-accuracy propagation flags.

## `sources/bpf-next/drivers/clk/clk-fixed-rate_test.h`
- Purpose: shared test constants for the fixed-rate KUnit suite.
- Important symbols/config: `TEST_FIXED_FREQUENCY` and `TEST_FIXED_ACCURACY` define expected DT-derived values.
- Dependencies/integration/risk/study notes: trivial header used only by the test file; low risk, but it anchors the OF test expectations.

## `sources/bpf-next/drivers/clk/clk-fractional-divider.c`
- Purpose: generic adjustable fractional-divider clock implementation using rational approximation, with optional zero-based encoding, power-of-two prescaler aid, endianness support, and debugfs exposure.
- Important symbols/config: `clk_fractional_divider_general_approximation()` is the key exported algorithm, `clk_fd_get_div()` decodes register fields into numerator/denominator, `clk_fd_determine_rate()` and `clk_fd_set_rate()` perform approximation and register programming, and `clk_fractional_divider_ops` exposes the CCF interface.
- Dependencies/integration/risk/study notes: depends on `rational_best_approximation()`, raw MMIO, and optional debugfs. Risks include subtle flag interactions (`ZERO_BASED`, `POWER_OF_TWO_PS`), direct `set_rate()` recomputing approximation instead of reusing a cached `determine_rate()` result, and no explicit validation for `m/n == 0` beyond returning parent rate in recalc.

## `sources/bpf-next/drivers/clk/clk-fractional-divider.h`
- Purpose: small public header exposing `clk_fractional_divider_ops` and the generic approximation helper.
- Important symbols/config: declaration of `clk_fractional_divider_general_approximation()` is the main reusable surface for custom fractional-divider drivers.
- Dependencies/integration/risk/study notes: used by the accompanying KUnit test and potentially by drivers wanting custom wrappers around the generic algorithm; no standalone risk beyond API stability expectations.

## `sources/bpf-next/drivers/clk/clk-fractional-divider_test.c`
- Purpose: KUnit tests for the generic fractional-divider approximation logic.
- Important symbols/config: four tests cover max-denominator/max-numerator behavior with and without `CLK_FRAC_DIVIDER_ZERO_BASED`, directly instantiating a minimal `struct clk_fractional_divider` and calling `clk_fractional_divider_general_approximation()`.
- Dependencies/integration/risk/study notes: focused narrowly on approximation boundaries, not on MMIO encoding/decoding, determine/set-rate integration, or `POWER_OF_TWO_PS` behavior. Good quick reference for expected numerator/denominator saturation semantics.

## `sources/bpf-next/drivers/clk/clk-fsl-flexspi.c`
- Purpose: Layerscape FlexSPI clock driver exposing a single divider clock implemented as a register-backed table divider.
- Important symbols/config: SoC-specific divider tables (`ls1028a_flexspi_divs`, `lx2160a_flexspi_divs`) are selected from match data; `fsl_flexspi_clk_probe()` maps the register block, fetches parent clock name from DT, registers a divider-table `clk_hw`, and publishes it with `devm_of_clk_add_hw_provider()`.
- Dependencies/integration/risk/study notes: depends on parent clock naming in DT and a shared MMIO resource that may belong to the parent device, hence manual `devm_ioremap()` instead of resource ownership helpers. Risk is low; divider encoding is table-driven and read-only from the framework perspective.

## `sources/bpf-next/drivers/clk/clk-fsl-sai.c`
- Purpose: exposes Freescale/NXP SAI bit clock and optional master clock as generic clocks using the SAI block’s divider/gate registers.
- Important symbols/config: `struct fsl_sai_data` handles register-layout variants, `struct fsl_sai_clk` embeds divider and gate substructures, `fsl_sai_clk_register()` assembles a composite clock from generic divider/gate ops, and `fsl_sai_of_clk_get()` supports either default BCLK lookup or indexed BCLK/MCLK lookup.
- Dependencies/integration/risk/study notes: depends on an enabled optional bus clock, MMIO register access, and generic composite/divider/gate infrastructure. Risks include hard-coded direction bits written directly into functional registers during registration, no explicit restore/readback logic, and provider ABI where `args_count`/argument interpretation must match DT consumers exactly.
