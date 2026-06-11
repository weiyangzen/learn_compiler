## `sources/bpf-next/drivers/clk/Kconfig`
Top-level clock framework configuration for `drivers/clk`: it defines capability flags (`HAVE_CLK`, `HAVE_CLK_PREPARE`, deprecated `HAVE_LEGACY_CLK`) and the main `COMMON_CLK` menu that gates nearly all common clock framework drivers. Important symbols are the per-driver `CONFIG_COMMON_CLK_*` and `CONFIG_CLK_*` options, their `depends on` platform/protocol guards, and the sourced sub-Kconfigs that fan out into vendor directories. Integration role is build-time feature selection for clock providers, protocol-backed clocks (`SCMI`, `SCPI`, `RPMI`), PMIC clocks, SoC drivers, and KUnit tests. Risks/study notes: legacy-vs-common exclusivity is enforced here; defaults such as `default ARCH_*` and `COMPILE_TEST` materially affect coverage, and KUnit entries at the bottom are the only visible test hooks in this subset.

## `sources/bpf-next/drivers/clk/Makefile`
Build manifest for the clock subsystem. It wires framework core objects (`clk.o`, divider/gate/mux/composite helpers), KUnit test objects plus embedded DT overlays, individual hardware drivers, and vendor subdirectories into the kernel build via `obj-$(CONFIG_...)`. Integration role is direct mapping from Kconfig symbols to translation units, including conditional helpers like `clk-conf.o` only when `CONFIG_OF=y` and `clk_kunit_helpers.o` only for built-in `COMMON_CLK`. Risks/study notes: comments require lexicographic ordering, so edits should preserve sort discipline; test coverage depends on the DTBO artifacts listed in `clk-test-y` and `clk-fixed-rate-test-y`.

## `sources/bpf-next/drivers/clk/actions/Kconfig`
Actions Semi OWL-family clock driver Kconfig. `CLK_ACTIONS` enables the shared Actions clock code, selects `REGMAP_MMIO` and `RESET_CONTROLLER`, and the SoC-specific booleans (`CLK_OWL_S500`, `CLK_OWL_S700`, `CLK_OWL_S900`) layer per-chip clock tables on top. Integration role is clean separation between common OWL primitives and chip descriptions. Risk/study note: SoC symbols default on for `ARCH_ACTIONS`, so board enablement likely pulls in a full CMU description automatically.

## `sources/bpf-next/drivers/clk/actions/Makefile`
Build map for the Actions OWL drivers. `clk-owl.o` is a composite object aggregating the reusable primitives (`owl-common`, gate/mux/divider/factor/composite/pll/reset), while `owl-s500.o`, `owl-s700.o`, and `owl-s900.o` are separate SoC description/probe units. Integration role is modular reuse: common CMU logic is linked once, SoC tables are linked conditionally. Study note: this split mirrors the code organization very closely.

## `sources/bpf-next/drivers/clk/actions/owl-common.c`
Common OWL probe/regmap glue. `owl_regmap_config` fixes 32-bit MMIO access with `.max_register = 0x00cc`; `owl_clk_regmap_init()` ioremaps resource 0, creates a regmap, stores it into every `owl_clk_common` in the descriptor, and caches it in `owl_clk_desc`; `owl_clk_probe()` registers each `clk_hw` and publishes a onecell OF provider. Dependencies are `platform_device`, `regmap`, and the common clock framework. Risks/study notes: `owl_clk_regmap_init()` logs and returns on regmap failure, but SoC probe callers in this subset do not check its return value before continuing.

## `sources/bpf-next/drivers/clk/actions/owl-common.h`
Shared OWL type definitions. `struct owl_clk_common` embeds `struct clk_hw` plus a `regmap`; `struct owl_clk_desc` groups clock arrays, onecell data, reset metadata, and the shared regmap for a SoC. Integration role is the object model that lets generic helpers operate on heterogeneous clock instances. Study note: `hw_to_owl_clk_common()` is the central cast used by every helper layer.

## `sources/bpf-next/drivers/clk/actions/owl-composite.c`
Composite-clock ops for OWL mux+gate+rate combinations. It exposes four `clk_ops` variants: divider-backed (`owl_comp_div_ops`), factor-backed, fixed-factor-backed, and pass-through; each reuses lower-level helpers for muxing, gating, and rate calculation/programming. Dependencies are the OWL mux/gate/divider/factor helpers plus core fixed-factor ops. Risks/study notes: fixed-factor `set_rate` intentionally no-ops and relies on `determine_rate` constraining requests; shared gate bits between multiple composites can couple enable behavior.

## `sources/bpf-next/drivers/clk/actions/owl-composite.h`
Declarations and construction macros for composite OWL clocks. `union owl_rate` stores the rate-control flavor, `struct owl_composite` combines mux/gate/rate state plus an optional `fix_fact_ops`, and macros like `OWL_COMP_DIV`, `OWL_COMP_FACTOR`, `OWL_COMP_FIXED_FACTOR`, and `OWL_COMP_PASS` build static clock descriptors with `CLK_HW_INIT*`. Integration role is SoC-table ergonomics: the big S500/S700/S900 files instantiate clocks almost entirely through these macros. Study note: these macros always initialize `.regmap = NULL`, relying on `owl_clk_regmap_init()` to patch instances later.

## `sources/bpf-next/drivers/clk/actions/owl-divider.c`
OWL wrapper around the generic divider clock logic. `owl_divider_helper_recalc_rate()` reads the register field via regmap and feeds it to `divider_recalc_rate()`, while `owl_divider_helper_set_rate()` computes a field value with `divider_get_val()` and rewrites only the target bits. Integration role is reusable divider behavior for standalone and composite clocks. Risks/study notes: helper writes ignore regmap return codes and always return 0; field extraction uses `(1 << width) - 1`, so correctness assumes small widths as used in the visible tables.

## `sources/bpf-next/drivers/clk/actions/owl-divider.h`
Data structures/macros for OWL divider clocks. `struct owl_divider_hw` captures register geometry and optional `clk_div_table`; `struct owl_divider` combines that with `owl_clk_common`; `OWL_DIVIDER_HW` and `OWL_DIVIDER` generate static instances. Integration role is declarative divider description for SoC tables and composite clocks. Study note: the API exposes both recalc and set-rate helpers so other clock types can embed divider semantics without duplicating code.

## `sources/bpf-next/drivers/clk/actions/owl-factor.c`
Implements lookup-table-based rational factor clocks. Core helpers scan `struct clk_factor_table` for encoding/value mappings, select the best factor for a requested rate (`owl_clk_val_best()` / `owl_factor_helper_round_rate()`), recalculate from hardware, and program the encoded selector field. Dependencies are the common clock framework, regmap, and the private factor table format defined locally. Risks/study notes: `_get_table_val()` assumes table ordering suitable for first-fit `<= rate`; writes ignore regmap errors; zero-divisor handling warns and falls back to `parent_rate`.

## `sources/bpf-next/drivers/clk/actions/owl-factor.h`
Header for factor clocks and tables. It defines `struct clk_factor_table`, `struct owl_factor_hw`, `struct owl_factor`, the `OWL_FACTOR` instantiation macro, and `div_mask()` for width-based field masking. Integration role is the ABI between SoC rate tables and the generic factor helper code. Study note: the table sentinel convention is `.div == 0`.

## `sources/bpf-next/drivers/clk/actions/owl-fixed-factor.h`
Minimal wrapper macro for plain fixed-factor clocks. `OWL_FIX_FACT` builds a `struct clk_fixed_factor` with `clk_fixed_factor_ops`, matching how the composite layer embeds fixed-factor behavior. Integration role is convenience for SoC descriptions that need immutable ratios without custom code. Study note: this file only declares, it does not implement any new behavior.

## `sources/bpf-next/drivers/clk/actions/owl-gate.c`
Implements simple gate semantics over regmap. `owl_gate_set()` handles both normal and `CLK_GATE_SET_TO_DISABLE` polarity, `owl_gate_clk_is_enabled()` reads back the bit with matching inversion, and `owl_gate_ops` exposes enable/disable/status. Integration role is the primitive gating block reused directly and inside composites. Risks/study notes: no locking is visible here, so concurrency assumptions are pushed down to regmap/hardware usage patterns.

## `sources/bpf-next/drivers/clk/actions/owl-gate.h`
Header for gate clocks. `struct owl_gate_hw` stores register/bit/polarity, `struct owl_gate` wraps it with `owl_clk_common`, and macros `OWL_GATE` / `OWL_GATE_NO_PARENT` generate clock instances. Integration role is declarative description of gate-only clocks across Actions SoCs. Study note: no-parent variants are used where the clock framework only needs an on/off handle.

## `sources/bpf-next/drivers/clk/actions/owl-mux.c`
OWL mux implementation over regmap. `owl_mux_helper_get_parent()` and `owl_mux_helper_set_parent()` read/modify the encoded parent field, and `owl_mux_ops` delegates rate decisions to `__clk_mux_determine_rate`. Integration role is parent selection for standalone mux clocks and composite clocks. Risks/study notes: the parent mask uses `BIT(width) - 1`, so it expects `width < word_bits`; setters do not validate the passed index against `num_parents`.

## `sources/bpf-next/drivers/clk/actions/owl-mux.h`
Header for mux clocks. It defines `struct owl_mux_hw`, `struct owl_mux`, macro constructors, helper prototypes, and `hw_to_owl_mux()`. Integration role is standardized mux metadata feeding both direct mux clocks and composite embeddings. Study note: SoC tables typically use `OWL_MUX_HW(...)` inline inside composite macros.

## `sources/bpf-next/drivers/clk/actions/owl-pll.c`
Implements OWL PLL behavior for three cases: table-driven PLLs, programmable multiplier PLLs, and fixed-frequency PLLs (`width == 0`). `owl_pll_determine_rate()` chooses a target value, `owl_pll_recalc_rate()` reads back hardware state, gate-style enable/disable uses a bit in the same register, and `owl_pll_set_rate()` writes the multiplier/table value then delays `pll_hw->delay` microseconds. Dependencies are regmap, clock framework helpers, and SoC-provided tables/limits. Risks/study notes: `set_rate()` clears with `~mul_mask(pll_hw)` instead of a shift-adjusted mask, which deserves scrutiny for nonzero `shift`; all regmap accesses are unchecked.

## `sources/bpf-next/drivers/clk/actions/owl-pll.h`
PLL metadata and instantiation macros. `struct clk_pll_table` maps encoded values to fixed rates; `struct owl_pll_hw` adds base frequency, bit positions, multiplier limits, optional delay, and optional table; macros create parented or parentless PLLs. Integration role is SoC PLL declaration, especially in S500/S700/S900 tables. Study note: `OWL_PLL_DEF_DELAY` is 50us unless overridden.

## `sources/bpf-next/drivers/clk/actions/owl-reset.c`
Reset-controller implementation for OWL CMUs. It maps reset IDs through `owl_reset_map`, asserts/deasserts with `regmap_update_bits()`, performs pulse reset with `udelay(1)`, and inverts status semantics because hardware uses `1 = deasserted` while the reset API expects `1 = asserted`. Integration role is per-SoC reset service sharing the same CMU regmap as clocks. Risks/study notes: `owl_reset_reset()` ignores the return codes from assert/deassert.

## `sources/bpf-next/drivers/clk/actions/owl-reset.h`
Reset-controller types for OWL SoCs. `struct owl_reset_map` binds reset IDs to register/bit pairs, and `struct owl_reset` packages the reset-controller device, mapping table, and regmap. Integration role is the descriptor format consumed by S500/S700/S900 probe code. Study note: `to_owl_reset()` is the only cast helper needed by the ops file.

## `sources/bpf-next/drivers/clk/actions/owl-s500.c`
Full clock/reset description for the Actions S500 CMU. It defines register offsets, per-PLL delays, parent-name arrays, factor/divider lookup tables, then statically instantiates dozens of PLL/mux/gate/divider/composite clocks, exports them through `s500_hw_clks`, defines reset lines in `s500_resets`, and registers both clock provider and reset controller in `s500_clk_probe()`. Dependencies are all OWL primitive headers plus dt-bindings for clock/reset IDs and `platform_device`. Risks/study notes: `owl_clk_regmap_init()` return value is dropped; several composites share the same gate/register resources; the file is the authoritative map from dt-binding IDs to hardware layout visible in this subset.

## `sources/bpf-next/drivers/clk/actions/owl-s700.c`
S700 CMU description analogous to S500 but with a different topology: extra mux layers (`cpu`, `noc*`, `hp_clk_mux`), CVBS PLL table, more USB-related no-parent gates, LCD/GPU clocks, and a smaller reset map. Integration role is the S700-specific onecell provider and reset controller driver bound by `"actions,s700-cmu"`. Risks/study notes: same unchecked `owl_clk_regmap_init()` pattern exists; there is explicit FIXME that reset registration should move to common code once all Owl SoCs support it.

## `sources/bpf-next/drivers/clk/actions/owl-s900.c`
Largest visible OWL SoC description, covering S900 clocks and resets. It adds assist/eDP PLLs, more I2C instances, split NAND clocks, multiple GPU subclocks, sensor/thermal/speed sensor clocks, and a large reset map spanning both reset registers. Integration role is again static hardware topology plus platform driver registration for `"actions,s900-cmu"`. Risks/study notes: the same probe error-handling gap exists; comments show policy decisions such as keeping `pwm2` ungated due to bootloader/backlight state uncertainty.

## `sources/bpf-next/drivers/clk/analogbits/Kconfig`
Single hidden/tristate Kconfig symbol for the Analog Bits WRPLL helper library. It exists to compile `wrpll-cln28hpc.o` when another driver selects it. Integration role is internal dependency plumbing rather than user-facing configuration. Study note: no prompt-visible `depends on` or `help`, so consumers must manage suitability themselves.

## `sources/bpf-next/drivers/clk/analogbits/Makefile`
Simple build rule mapping `CONFIG_CLK_ANALOGBITS_WRPLL_CLN28HPC` to `wrpll-cln28hpc.o`. Integration role is to expose the library object to whichever SoC/IP driver selects it. Study note: this directory is purely helper code in the visible subset.

## `sources/bpf-next/drivers/clk/analogbits/wrpll-cln28hpc.c`
Reusable configuration library for the CLN28HPC wide-range PLL, not a standalone hardware driver. It defines operating bounds, computes filter range, feedback-divider behavior, `DIVQ`, cached parent-rate metadata, full rate configuration (`wrpll_configure_for_rate()`), output-rate reconstruction, and lock-time reporting; exported GPL symbols are the library ABI. Dependencies are the public header `linux/clk/analogbits-wrpll-cln28hpc.h` plus math helpers. Risks/study notes: external feedback mode is explicitly unsupported in `wrpll_calc_output_rate()`, `__wrpll_calc_divq()` uses `0` as an error sentinel, and callers must provide a preinitialized `wrpll_cfg`.

## `sources/bpf-next/drivers/clk/aspeed/Kconfig`
Kconfig for Aspeed clock drivers. `COMMON_CLK_ASPEED` covers older BMC generations (AST2400/2500), selects `MFD_SYSCON` and `RESET_CONTROLLER`; `COMMON_CLK_AST2700` separately enables AST2700 support. Integration role is split by hardware generation, matching the later source layout. Study note: `clk-ast2600.c` is not toggled here directly; it is built from `CONFIG_MACH_ASPEED_G6`.

## `sources/bpf-next/drivers/clk/aspeed/Makefile`
Build manifest for Aspeed clock drivers. `clk-aspeed.o` covers AST2400/2500 shared logic, `clk-ast2600.o` is tied to `CONFIG_MACH_ASPEED_G6`, and `clk-ast2700.o` is tied to `CONFIG_COMMON_CLK_AST2700`. Integration role is straightforward mapping from SoC generation symbols to implementation files. Study note: AST2600 support is separated from the older shared file despite reusing some header types.

## `sources/bpf-next/drivers/clk/aspeed/clk-aspeed.c`
AST2400/AST2500 clock and reset controller implementation. It defines register layout, static gate metadata, SoC-specific divider tables and PLL parsers (`aspeed_ast2400_calc_pll`, `aspeed_ast2500_calc_pll`), custom gate ops that assert reset before ungating clocks, reset-controller ops, early `CLK_OF_DECLARE` init for essential clocks, and a platform probe that registers the broader gate/divider tree. Dependencies are syscon/regmap, OF, the common clock framework, and dt-bindings. Risks/study notes: early-init and platform-probe paths share global state (`aspeed_clk_data`, `scu_base`); some TODOs note missing parent/mux knowledge; several `clk_hw_register_*` calls return heap-backed clocks without visible teardown because they are intended to live for system lifetime.

## `sources/bpf-next/drivers/clk/aspeed/clk-aspeed.h`
Shared Aspeed clock/reset structures. It defines static gate metadata (`aspeed_gate_data`), runtime gate objects with embedded reset semantics (`aspeed_clk_gate`), reset controller wrapper (`aspeed_reset`), and SoC-specific divisor/PLL callbacks (`aspeed_clk_soc_data`). Integration role is common typing across `clk-aspeed.c` and AST2600 support. Study note: `calc_pll` in `aspeed_clk_soc_data` is the main abstraction point between AST2400 and AST2500 math.

## `sources/bpf-next/drivers/clk/aspeed/clk-ast2600.c`
AST2600/G6 clock driver with separate early-init and platform-probe phases. It defines a much larger gate table, divisor tables, PLL calculators (`ast2600_calc_pll`, revision-sensitive `ast2600_calc_apll`), custom gate and reset ops for split 32-bit stop/reset registers, early `CLK_OF_DECLARE_DRIVER` setup for core clocks, and a probe path that registers muxes/dividers/gates for peripherals such as eMMC, SDIO, MACs, I3C, video, and UARTs. Dependencies are syscon/regmap, dt-bindings, and the shared Aspeed header. Risks/study notes: behavior depends on silicon revision `soc_rev`; code directly pokes some registers for policy (`d1clk`, I3C source/divider) before registration; like older Aspeed code, it uses global clock tables with deferred placeholders.

## `sources/bpf-next/drivers/clk/aspeed/clk-ast2700.c`
Data-driven AST2700 clock driver covering two SCUs (`scu0` and `scu1`). It defines a generic `ast2700_clk_info` schema for fixed/fixed-factor/display/pll/mux/divider/gate/uart-pll clocks, large static clock descriptor tables, helper constructors that derive rates from hardware registers, custom gate ops for clear-on-enable semantics, and a single probe that walks the descriptor array, registers each clock, adds the OF provider, and creates an auxiliary reset device. Dependencies are platform/auxiliary bus infrastructure, clk-provider APIs, dt-bindings, and direct MMIO access. Risks/study notes: correctness depends heavily on descriptor ordering because parent `clk_hw` pointers are resolved from previously registered IDs; some helpers branch on revision register contents and strap bits, so silicon-version-specific behavior is embedded in rate derivation.

## `sources/bpf-next/drivers/clk/at91/Makefile`
Build manifest for Atmel/Microchip AT91 PMC clock support. It always builds the PMC core pieces and conditionally includes feature blocks (audio PLL, UTMI, USB, generated clocks, etc.) and SoC-specific files like `at91rm9200.o`, `at91sam9260.o`, `sama5d*`, and `sam9x*`. Integration role is the top-level linker map for AT91 clock provider implementations. Study note: many SoC objects share common helpers through `pmc.o` and related files not shown here.

## `sources/bpf-next/drivers/clk/at91/at91rm9200.c`
Clock-provider setup for the AT91RM9200 PMC using `CLK_OF_DECLARE`. It defines master-clock and PLL characteristics, enumerates system/peripheral clock IDs, then `at91rm9200_pmc_setup()` allocates `pmc_data`, resolves `slow_xtal`/`main_xtal`, registers main oscillator/main clock, PLLA/PLLB, master prescaler/divider, USB clock, programmable clocks, system clocks, and peripheral clocks, finally publishing them through `of_clk_add_hw_provider()`. Dependencies are the AT91 PMC helper APIs from `pmc.h`, syscon/regmap, OF clock naming, and dt-bindings. Risks/study notes: error handling frees only `pmc_data`; registered clocks before failure are not explicitly unwound here, consistent with one-shot early init.

## `sources/bpf-next/drivers/clk/at91/at91sam9260.c`
Shared PMC setup code for multiple AT91SAM926x-family variants (`sam9260`, `sam9g20`, `sam9261`, `sam9263`) driven by `struct at91sam926x_data`. The file encodes per-variant PLL/master characteristics and system/peripheral clock ID tables, then `at91sam926x_pmc_setup()` performs clock registration similar to RM9200, optionally adding a slow-clock mux (`has_slck`) and variant-specific PLL layouts/characteristics before exporting via OF. Integration role is a parameterized family implementation reused by several `CLK_OF_DECLARE` entries. Risks/study notes: the data tables are the key study target because variant differences are almost entirely declarative; like RM9200, resource lifetime assumes boot-time provider registration rather than hot-unplug safety.
