## `sources/bpf-next/drivers/clk/socfpga/clk-s10.c`
Purpose: Stratix 10 clock-manager driver that instantiates the SoC clock tree from static descriptor tables, maps MMIO registers, and publishes a `clk_hw_onecell_data` provider.

Important symbols/configuration: large `clk_parent_data` mux tables define legal parents; `s10_pll_clks`, `s10_main_perip_c_clks`, `s10_main_perip_cnt_clks`, and `s10_gate_clks` describe PLLs, peripheral clocks, counters, and gates with register offsets/bit positions; `s10_clkmgr_init()` allocates `struct stratix10_clock_data`, initializes all slots to `-ENOENT`, registers clock classes, and calls `of_clk_add_hw_provider()`.

Dependencies/integration: depends on `dt-bindings/clock/stratix10-clock.h` for IDs and on helper constructors from `stratix10-clk.h`/its implementation (`s10_register_pll`, `s10_register_periph`, `s10_register_cnt_periph`, `s10_register_gate`). Integrates as a `platform_driver` matched by `"intel,stratix10-clkmgr"` and started via `core_initcall()`.

Risks: registration helpers log and continue on per-clock failure, so provider registration can succeed with a partially missing tree; correctness is table-driven, so bad offsets/parent tables silently miswire rates; no error check on `of_clk_add_hw_provider()` return.

Study notes: this file is mostly data modeling of hardware topology. Read it together with the helper implementations to understand how `gate_reg`, `div_reg`, `bypass_reg`, and fixed-divider fields are interpreted.

## `sources/bpf-next/drivers/clk/socfpga/clk.c`
Purpose: early device-tree glue for older SoCFPGA clock drivers.

Important symbols/configuration: `CLK_OF_DECLARE(...)` binds DT compatibles such as `"altr,socfpga-pll-clock"` and `"altr,socfpga-a10-gate-clk"` to init routines.

Dependencies/integration: depends entirely on init functions declared in `clk.h`; integrates through the legacy `CLK_OF_DECLARE` path rather than a `platform_driver`.

Risks: no local logic; behavior is fully delegated to external init functions.

Study notes: this is a registration index. The compatible strings are the main useful artifact here.

## `sources/bpf-next/drivers/clk/socfpga/clk.h`
Purpose: shared declarations and register-layout constants for SoCFPGA clock code.

Important symbols/configuration: manager offsets (`CLKMGR_CTRL`, `CLKMGR_BYPASS`, `CLKMGR_L4SRC`, `CLKMGR_PERPLL_SRC`), helper macros for SDMMC sysmgr programming, global base pointers `clk_mgr_base_addr` / `clk_mgr_a10_base_addr`, and lightweight structs `socfpga_pll`, `socfpga_gate_clk`, `socfpga_periph_clk`.

Dependencies/integration: includes CCF definitions from `<linux/clk-provider.h>`; prototypes older SoCFPGA and Arria10 init functions used by `clk.c`.

Risks: global MMIO base pointers imply shared mutable state across implementation files; `streq` is a raw `strcmp` wrapper with no NULL protection.

Study notes: this header defines the legacy data model; the real behavior lives in implementation files not shown here.

## `sources/bpf-next/drivers/clk/socfpga/stratix10-clk.h`
Purpose: descriptor schema and constructor prototypes for Stratix 10, N5X, and Agilex-family clock drivers.

Important symbols/configuration: `struct stratix10_clock_data` wraps MMIO base plus `clk_hw_onecell_data`; descriptor structs encode IDs, names, parent lists, register offsets, mux/divider/bypass metadata; prototypes expose family-specific registration helpers like `s10_register_gate()` and `agilex5_register_pll()`.

Dependencies/integration: consumed by `clk-s10.c` and presumably peer SoC drivers; relies on CCF core types (`clk_hw`, `clk_parent_data`).

Risks: ABI between table files and helper implementations is entirely positional; field misuse causes subtle runtime clock errors.

Study notes: understanding these structs is prerequisite for reading any Stratix/Agilex table-driven clock file.

## `sources/bpf-next/drivers/clk/sophgo/Kconfig`
Purpose: Kconfig surface for Sophgo clock-controller drivers.

Important symbols/configuration: feature switches for `CLK_SOPHGO_CV1800`, `CLK_SOPHGO_SG2042_PLL`, `CLK_SOPHGO_SG2042_CLKGEN`, `CLK_SOPHGO_SG2042_RPGATE`, `CLK_SOPHGO_SG2044`, and `CLK_SOPHGO_SG2044_PLL`; dependency chain makes SG2042 clockgen depend on PLL and rpgate depend on clockgen; SG2044 PLL selects `MFD_SYSCON` and `REGMAP_MMIO`.

Dependencies/integration: controls which objects in the local `Makefile` build and documents expected oscillator/parent prerequisites.

Risks: text descriptions reveal tight inter-driver ordering assumptions; misconfigured kernels can build only partial Sophgo clock support.

Study notes: useful for understanding product split: CV18xx monolithic controller, SG2042 split PLL/clkgen/rpgate, SG2044 split PLL/common clock.

## `sources/bpf-next/drivers/clk/sophgo/Makefile`
Purpose: build composition for Sophgo clock drivers.

Important symbols/configuration: `clk-sophgo-cv1800.o` is composed from `clk-cv1800.o`, `clk-cv18xx-common.o`, `clk-cv18xx-ip.o`, and `clk-cv18xx-pll.o`; SG2042 and SG2044 each build as separate objects keyed by Kconfig options.

Dependencies/integration: mirrors the architectural split declared in Kconfig.

Risks: none beyond build wiring; object aggregation shows which files are internal support versus top-level drivers.

Study notes: use this to locate the CV1800 implementation stack quickly.

## `sources/bpf-next/drivers/clk/sophgo/clk-cv1800.c`
Purpose: top-level CV1800/CV1810/SG2000 clock-controller driver plus the static definition of the full CV18xx clock tree.

Important symbols/configuration: macro-instantiated PLLs, muxes, bypass dividers, gates, MMUX CPU clocks, and `clk_hw_onecell_data` tables (`cv1800_hw_clks`, `cv1810_hw_clks`); `cv18xx_clk_disable_auto_pd()` clears auto power-down on selected PLL outputs; SoC-specific `pre_init` hooks adjust unsupported/unsafe clocks (`cv1800_pre_init()` disables `clk_disp_src_vip`; `cv18xx_clk_disable_a53()` forces A53-related bypass bits).

Dependencies/integration: depends on register definitions in `clk-cv1800.h`, common clock primitives in `clk-cv18xx-common.h`, IP clock ops/macros in `clk-cv18xx-ip.h`, and PLL ops/macros in `clk-cv18xx-pll.h`; integrates as a `platform_driver` with several `compatible` strings and publishes onecell providers.

Risks: almost all behavior is static-data driven, so wrong register/bit metadata propagates widely; multiple clocks intentionally share gates or parents, which makes independence hardware-dependent; registration stops on first `devm_clk_hw_register()` failure, so one bad clock prevents provider creation; pre-init writes hardware state before registration.

Study notes: this file is the authoritative clock tree description. Separate mental layers: PLL roots, fabric/system clocks, peripheral gates, then per-SoC exported index tables.

## `sources/bpf-next/drivers/clk/sophgo/clk-cv1800.h`
Purpose: CV1800 register map and exported clock-count constants.

Important symbols/configuration: `CV1800_CLK_MAX` and `CV1810_CLK_MAX` derive from DT binding IDs; register offsets cover PLL blocks, synthesizer controls, enable/select/bypass registers, and every divider register used by `clk-cv1800.c`.

Dependencies/integration: included by the top-level driver and support code to turn macro-generated descriptors into MMIO accesses.

Risks: all later logic assumes these offsets match silicon exactly; count macros must stay aligned with DT binding enumerations.

Study notes: this is the hardware address glossary for CV18xx clock code.

## `sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-common.c`
Purpose: low-level shared helpers for CV18xx clock blocks.

Important symbols/configuration: `cv1800_clk_setbit()`, `cv1800_clk_clearbit()`, `cv1800_clk_checkbit()` provide locked bit manipulation; `cv1800_clk_wait_for_lock()` polls PLL lock with `PLL_LOCK_TIMEOUT_US`.

Dependencies/integration: used by gate/div/mux/PLL ops through `struct cv1800_clk_common`.

Risks: helpers assume all fields are single bits; poll timeout only warns, so callers can continue after failed PLL lock.

Study notes: small but foundational; nearly every CV18xx clock op bottoms out here.

## `sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-common.h`
Purpose: common CV18xx clock base types and register-field macros.

Important symbols/configuration: `struct cv1800_clk_common`, `cv1800_clk_regbit`, `cv1800_clk_regfield`, conversion helper `hw_to_cv1800_clk_common()`, and macros for field extraction/setting like `cv1800_clk_regfield_get()` / `cv1800_clk_regfield_set()`.

Dependencies/integration: included by both IP-clock and PLL subsystems; wraps CCF `clk_hw` with shared `base` and `lock`.

Risks: `initval` semantics are overloaded and later interpreted differently depending on width and enable bits; consumers must honor those conventions exactly.

Study notes: this header explains the mini register-description DSL used throughout CV18xx code.

## `sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-ip.c`
Purpose: implementation of CV18xx non-PLL clock ops: gate, divider, bypass divider, mux, bypass mux, multi-mux CPU clocks, and audio fractional clocks.

Important symbols/configuration: `cv1800_clk_gate_ops`, `cv1800_clk_div_ops`, `cv1800_clk_bypass_div_ops`, `cv1800_clk_mux_ops`, `cv1800_clk_bypass_mux_ops`, `cv1800_clk_mmux_ops`, `cv1800_clk_audio_ops`; rate selection is centralized in `mux_helper_determine_rate()`; divider programming uses `DIV_SET_EN_DIV_FACTOR`; MMUX logic maps parents through `parent2sel` / `sel2parent`.

Dependencies/integration: consumes the common structs/macros from `clk-cv18xx-common.h` and serves all macro-instantiated objects in `clk-cv1800.c`.

Risks: several paths depend on bypass/selector bits reflecting live hardware state; `mmux_set_parent()` writes `index` directly into the mux field instead of an explicit selector mapping, so correctness depends on descriptor tables matching hardware encoding; audio rate programming reduces M/N by GCD but does no explicit bounds validation here.

Study notes: this is the behavioral core for most CV18xx clocks. The shared rate-selection helper is the main abstraction to understand.

## `sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-ip.h`
Purpose: type definitions and macro constructors for CV18xx gate/div/mux/audio clock objects.

Important symbols/configuration: object structs `cv1800_clk_gate`, `cv1800_clk_div`, `cv1800_clk_bypass_div`, `cv1800_clk_mux`, `cv1800_clk_bypass_mux`, `cv1800_clk_mmux`, `cv1800_clk_audio`; constructor macros like `CV1800_GATE`, `CV1800_BYPASS_MUX`, `CV1800_MMUX`, `CV1800_ACLK`.

Dependencies/integration: used heavily by `clk-cv1800.c`; paired with ops exported from `clk-cv18xx-ip.c`.

Risks: macros encode object layout assumptions and can hide complex initialization details; a wrong parent array or register argument creates a valid object with incorrect runtime behavior.

Study notes: read the macro expansions once to understand what the many static declarations in `clk-cv1800.c` really build.

## `sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-pll.c`
Purpose: CV18xx PLL algorithms for integral and fractional PLLs.

Important symbols/configuration: `cv1800_clk_ipll_ops` and `cv1800_clk_fpll_ops`; `ipll_calc_rate()` / `ipll_find_rate()` search valid pre/div/post combinations; `pll_get_mode_ctrl()` chooses `mode` and `ictrl` satisfying hardware inequalities; fractional mode uses synthesizer state (`pll_syn->en`, `clk_half`, `set`) and binary-search-like tuning in `fpll_find_synthesizer()`.

Dependencies/integration: relies on limits/macros from `clk-cv18xx-pll.h` and shared bit helpers from `clk-cv18xx-common.h`; backs the PLL objects declared in `clk-cv1800.c`.

Risks: search loops can be expensive but bounded by small ranges; some setters ignore helper return codes and proceed; lock-wait failure only warns; behavior differs materially depending on synthesizer enable bit.

Study notes: two separate models exist here: plain integer PLL and synthesizer-assisted fractional PLL. Keep them distinct while tracing rate changes.

## `sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-pll.h`
Purpose: PLL descriptor types, register-field macros, and constructor macros for CV18xx PLL objects.

Important symbols/configuration: `struct cv1800_clk_pll_limit`, `struct cv1800_clk_pll_synthesizer`, packed field masks for pre/post div, mode, div, and ictrl, plus `CV1800_INTEGRAL_PLL` / `CV1800_FACTIONAL_PLL`.

Dependencies/integration: used by `clk-cv18xx-pll.c` and `clk-cv1800.c`.

Risks: the header encodes raw register layout; `FACTIONAL` is misspelled in macro names but used consistently.

Study notes: this file defines the PLL register grammar that the algorithm file manipulates.

## `sources/bpf-next/drivers/clk/sophgo/clk-sg2042-clkgen.c`
Purpose: SG2042 clock-generator driver covering dividers, muxes, and gates downstream of separate PLL providers.

Important symbols/configuration: custom `sg2042_divider_clock`, `sg2042_gate_clock`, `sg2042_mux_clock`; clock hierarchy is split into level-1 gates/dividers, muxes, then level-2 dividers/gates; divider writes use a reset-assert/update/deassert sequence; muxes use `sg2042_mux_table = {1, 0}` to map parent index to hardware encoding; notifier `sg2042_mux_notifier_cb()` temporarily switches mutable muxes to `fpll` during rate changes.

Dependencies/integration: depends on `dt-bindings/clock/sophgo,sg2042-clkgen.h`, common storage in `clk-sg2042.h`, and parent clock names exported by the SG2042 PLL driver; publishes a onecell provider via `platform_driver`.

Risks: allocation size uses the count of declared clocks rather than an explicit max ID, so it assumes clock IDs are dense and zero-based; several comments document knowingly inaccurate modeled rates due to hidden fixed 1/2 dividers; notifier hardcodes parent index `1` as `fpll`; some clocks are intentionally read-only because hardware width is insufficient.

Study notes: registration order matters because arrays like `clk_gate_ddr01_div0` are backfilled with registered parent `clk_hw` pointers. The comments around mux encoding are worth reading closely.

## `sources/bpf-next/drivers/clk/sophgo/clk-sg2042-pll.c`
Purpose: SG2042 PLL provider implementing MPLL/FPLL/DPLL rate calculation and programming.

Important symbols/configuration: `struct sg2042_pll_clock`; `sg2042_pll_ctrl` holds `fbdiv/postdiv/refdiv`; `sg2042_get_pll_ctl_setting()` brute-forces valid settings subject to REFDIV/FBDIV/VCO/output limits; `sg2042_pll_enable()` polls lock/updating bits and toggles enable bits in `R_PLL_CLKEN_CONTROL`; FPLL and DPLLs are registered read-only while MPLL is writable.

Dependencies/integration: depends on `dt-bindings/clock/sophgo,sg2042-pll.h` and `clk-sg2042.h`; parent clocks are firmware names like `"cgi_main"` and `"cgi_dpll0"`.

Risks: provider allocation again assumes IDs fit in `ARRAY_SIZE(sg2042_pll_clks)` slots; enable path warns but continues on poll failure; `determine_rate` always returns `0` even when no valid rate was found, using `proper_rate = 0` as the signal.

Study notes: this file models PLL math directly from hardware formulas and is independent from the clkgen topology file except for parent naming.

## `sources/bpf-next/drivers/clk/sophgo/clk-sg2042-rpgate.c`
Purpose: SG2042 RP-subsystem gate-only clock provider for RXU and MP blocks.

Important symbols/configuration: many `SG2042_GATE_FW` entries target `R_RP_RXU_CLK_ENABLE` and per-MP control registers; all clocks use firmware parent `"rpgate"`.

Dependencies/integration: depends on `dt-bindings/clock/sophgo,sg2042-rpgate.h` and `clk-sg2042.h`; uses `devm_clk_hw_register_gate_parent_data()` and exposes a separate provider matched by `"sophgo,sg2042-rpgate"`.

Risks: same dense-ID assumption as the other SG2042 drivers; MP gates are marked critical, so tree behavior depends on those flags staying aligned with boot requirements.

Study notes: this file is intentionally simple: just gate registration over SYS_CTRL offsets.

## `sources/bpf-next/drivers/clk/sophgo/clk-sg2042.h`
Purpose: tiny shared header for SG2042 drivers.

Important symbols/configuration: `struct sg2042_clk_data` bundles MMIO base and `clk_hw_onecell_data`.

Dependencies/integration: included by SG2042 PLL, clkgen, and rpgate drivers.

Risks: none locally.

Study notes: only a common container, but it explains why the three SG2042 drivers share similar probe/allocation code.

## `sources/bpf-next/drivers/clk/sophgo/clk-sg2044-pll.c`
Purpose: SG2044 PLL controller driver using `regmap`/syscon rather than raw per-device MMIO.

Important symbols/configuration: `struct sg2044_pll`, `struct sg2044_pll_internal`, and `sg2044_pll_limit`; `sg2044_compute_pll_setting()` searches REFDIV/FBDIV/postdiv values subject to VCO/output limits; `sg2044_pll_set_rate()` updates VCO range select, calibration bits, and update-enable bits before re-enabling the PLL; many PLL instances are declared read-only (`FPLL*`, `DPLL*`) while `MPLL*` are writable.

Dependencies/integration: depends on `dt-bindings/clock/sophgo,sg2044-pll.h`, `regmap`, and the parent device’s syscon node via `device_node_to_regmap()`; registers clocks through a `platform_device_id` table, not OF match data.

Risks: `sg2044_pll_update_vcosel()` return value is ignored by `sg2044_pll_set_rate()`; ID-to-slot sizing assumes IDs are compact within `desc->num_pll`; writable/reconfigurable behavior is split across two register halves, so partial write failure could leave mismatched state.

Study notes: unlike SG2042, the PLL provider is not a standalone MMIO island; it is layered on a parent syscon/regmap and offsets into a shared block.

## `sources/bpf-next/drivers/clk/sophgo/clk-sg2044.c`
Purpose: main SG2044 clock-controller driver for dividers, muxes, and gates downstream of PLLs.

Important symbols/configuration: core types `sg2044_div`, `sg2044_mux`, `sg2044_gate`; gateable dividers use branch-enable plus assert/update sequencing; muxes use `sg2044_mux_table` and a notifier that temporarily forces parent `0` during rate changes; huge static descriptor sets define fixed/main system roots, DDR muxes, timer/peripheral dividers, and final gates. `sg2044_clk_init_ctrl()` registers divs, then muxes, then gates, fixing up parent `clk_hw` references for gate registration.

Dependencies/integration: depends on `dt-bindings/clock/sophgo,sg2044-clk.h` and parent PLL providers named through `fw_name` parent data; integrates as an OF `platform_driver`.

Risks: `num_clks` is computed as `num_div + num_gate + num_mux`, so correctness assumes exported IDs are dense over that range; PLL clocks are referenced by firmware names only and are not locally validated beyond registration; notifier parent fallback is hardcoded to parent `0`.

Study notes: conceptually similar to SG2042 clkgen but with a different implementation style: direct use of generic `clk_mux_ops`/`clk_gate_ops`, custom div ops, and explicit parent fixup for gate registration.

## `sources/bpf-next/drivers/clk/spacemit/Kconfig`
Purpose: Kconfig menu for SpacemiT CCU support.

Important symbols/configuration: umbrella `SPACEMIT_CCU` selects `AUXILIARY_BUS` and `MFD_SYSCON`; SoC-specific `SPACEMIT_K1_CCU` and `SPACEMIT_K3_CCU` select the umbrella option.

Dependencies/integration: drives the local Makefile and indicates SpacemiT clock support is organized around a shared CCU library with per-SoC frontends.

Risks: no runtime logic; just build gating.

Study notes: useful for understanding the split between common CCU code and SoC instances.

## `sources/bpf-next/drivers/clk/spacemit/Makefile`
Purpose: build wiring for SpacemiT clock-controller code.

Important symbols/configuration: shared `spacemit-ccu.o` aggregates `ccu_common.o`, `ccu_pll.o`, `ccu_mix.o`, and `ccu_ddn.o`; SoC-specific objects `spacemit-ccu-k1.o` and `spacemit-ccu-k3.o` add `ccu-k1.o` / `ccu-k3.o`.

Dependencies/integration: reflects the two-layer architecture implied by Kconfig.

Risks: none locally.

Study notes: only the composition is visible here; actual CCU behavior is outside the provided subset.
