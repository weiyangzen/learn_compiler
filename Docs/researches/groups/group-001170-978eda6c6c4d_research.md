## `sources/bpf-next/drivers/clk/rockchip/clk-rv1126b.c`
Purpose: RV1126B clock-controller description and registration for the Rockchip CRU. It builds the SoC clock tree from static tables, wires reset/restart support, and publishes the provider to DT consumers.

- Important symbols: `rv1126b_pll_rates` defines supported PLL rates; `rv1126b_cpuclk_rates` defines CPU parent-rate to divider mappings; `PNAME(...)` arrays define mux parent sets; `rv1126b_pll_clks` and `rv1126b_clk_branches` are the core data tables; `rv1126b_clk_init()` performs mapping, registration, reset hookup, restart notifier registration, and final PVTPLL source programming.
- Configuration/mechanics: uses `CLK_MUX_HIWORD_MASK`, `CLK_DIVIDER_HIWORD_MASK`, and `CLK_GATE_HIWORD_MASK | CLK_GATE_SET_TO_DISABLE`, matching Rockchip hiword-write register semantics. Many clocks are marked `CLK_IS_CRITICAL`, so their default enable state matters for boot survival.
- Dependencies: relies on Rockchip helper APIs from `clk.c`/`clk.h`, DT clock IDs from `dt-bindings/clock/rockchip,rv1126b-cru.h`, and reset setup from `rv1126b_rst_init()`.
- Integration role: this is the SoC-specific consumer of the generic Rockchip clock framework. It registers both early with `CLK_OF_DECLARE(rv1126b_cru, ...)` and via a built-in platform driver using the same init callback.
- Risks: the branch/reset tables are very large and hand-maintained; a wrong register offset, mux parent order, or critical-clock flag can silently break whole domains. The explicit post-init `writel_relaxed()` calls force PVTPLL selection on several domain roots and should match hardware expectations exactly.
- Study notes: the clock tree is organized by domains (`pd_npu`, `pd_vepu`, `pd_vi`, `pd_vdo`, `pd_pmu`, etc.), which is the easiest way to read the file. The dual init entry points are worth checking when tracing probe/boot order.

## `sources/bpf-next/drivers/clk/rockchip/clk.c`
Purpose: generic Rockchip clock-registration library used by SoC-specific clock drivers.

- Important symbols: `rockchip_clk_register_branch()` builds mux/div/gate composites; `rockchip_clk_register_frac_branch()` handles fractional dividers plus optional child muxes and notifiers; `rockchip_clk_init[_early]()` allocates provider state; `rockchip_clk_register_branches()` is the main dispatcher over `enum rockchip_clk_branch_type`; `rockchip_register_restart_notifier()` wires global restart handling.
- Dependencies: common clock framework, syscon/regmap for GRF-backed clocks, platform-device core for late linked gates, and external helpers declared in `clk.h` such as PLL/MMC/DDR/inverter/halfdiv registration.
- Integration role: all Rockchip per-SoC files describe clocks in table form and hand them to this file. It is the main translation layer from Rockchip’s table DSL into registered `struct clk` objects.
- Risks: restart state is stored in file-global statics (`rst_base`, `reg_restart`, `cb_restart`), so it is not naturally multi-instance safe. `rockchip_clk_register_factor_branch()` treats `gate_offset == 0` as “no gate”, which makes register offset 0 unusable for gated factor clocks. `rockchip_clk_register_branches()` silently continues on bad entries after logging.
- Study notes: fractional clocks are special because rate changes temporarily remux through the fractional parent via a notifier; this is one of the few places with runtime coordination logic rather than static registration.

## `sources/bpf-next/drivers/clk/rockchip/clk.h`
Purpose: shared Rockchip clock definitions, register-offset macros, data structures, and table-construction macros.

- Important symbols: `HIWORD_UPDATE()` encodes Rockchip hiword writes; the many `*_CLKSEL_CON`, `*_CLKGATE_CON`, `*_SOFTRST_CON`, and PLL macros encode CRU layouts for multiple SoCs; `struct rockchip_clk_provider`, `struct rockchip_pll_clock`, `struct rockchip_clk_branch`, and `struct rockchip_cpuclk_rate_table` are the core ABI between SoC files and `clk.c`.
- Configuration/mechanics: the macro DSL (`PLL`, `COMPOSITE`, `MUX`, `DIV`, `GATE`, `FACTOR`, `COMPOSITE_FRAC`, etc.) is how SoC files describe trees declaratively.
- Dependencies: kernel clock framework, regmap, device tree, and reset-controller support. The header also exposes SoC-specific reset init entry points such as `rv1126b_rst_init()`.
- Integration role: this header is the contract between the static SoC tables and the generic registration code.
- Risks: correctness depends entirely on hardcoded register layouts and parent ordering. Many macros use compound literals for one-parent arrays; they are fine for static initializers, but this DSL assumes that usage pattern. Sentinel conventions vary (`gate_offset = -1` in most branch macros, but factor registration also treats `0` specially).
- Study notes: read this file first to decode the SoC table files; most of their apparent complexity is macro expansion rather than unique logic.

## `sources/bpf-next/drivers/clk/rockchip/gate-link.c`
Purpose: runtime-PM-aware registration path for “linked gate” Rockchip clocks that must keep another clock prepared through PM clock management.

- Important symbols: `rk_clk_gate_link_register()` registers the gate itself; `rk_clk_gate_link_probe()` enables runtime PM, creates a `pm_clk` domain, looks up the linked clock by ID, adds it to PM tracking, and then registers the gate; `rk_clk_gate_link_pm_ops` delegates suspend/resume to `pm_clk_*`.
- Dependencies: `pm_runtime`, `pm_clock`, Rockchip provider lookup helpers, and the platform device created by `rockchip_clk_register_late_branches()`.
- Integration role: this implements `branch_linked_gate`, which is intentionally excluded from the normal immediate registration path in `clk.c`.
- Risks: `rockchip_clk_get_lookup()` return value is passed to `pm_clk_add_clk()` without local validation, so late-registration ordering or bad IDs would surface here. Cleanup only removes the linked PM clock on the registration failure path.
- Study notes: this is a small adapter layer; the real design point is that some gates need runtime PM semantics instead of plain `clk_register_gate()`.

## `sources/bpf-next/drivers/clk/rockchip/rst-rk3506.c`
Purpose: RK3506 reset-controller lookup table mapping DT reset IDs to CRU soft-reset bit positions.

- Important symbols: `RK3506_CRU_RESET_OFFSET()` encodes `[id] = reg * 16 + bit`; `rk3506_register_offset[]` is the mapping; `rk3506_rst_init()` registers it through `rockchip_register_softrst_lut()`.
- Dependencies: DT reset ID definitions from `dt-bindings/reset/rockchip,rk3506-cru.h` and generic soft-reset support from `softrst.c`.
- Integration role: bridges the SoC-specific reset namespace to the generic Rockchip reset controller.
- Risks: this table is hand-maintained and sparse-looking; any mismatch with DT bindings or TRM bit numbering will reset the wrong block. Because uninitialized designated-array holes default to zero, correctness assumes the ID space and initializers are aligned safely.
- Study notes: unlike newer multi-CRU SoCs, this file only maps one CRU reset space rooted at `RK3506_SOFTRST_CON(0)`.

## `sources/bpf-next/drivers/clk/rockchip/rst-rk3528.c`
Purpose: RK3528 reset lookup table for the generic Rockchip soft-reset controller.

- Important symbols: `RK3528_CRU_RESET_OFFSET()`, `rk3528_register_offset[]`, and `rk3528_rst_init()`.
- Dependencies: `dt-bindings/reset/rockchip,rk3528-cru.h` plus `rockchip_register_softrst_lut()`.
- Integration role: publishes the RK3528 reset-controller mapping using hiword-mask writes.
- Risks: very large manual table; comments show some organization by `SOFTRST_CONxx`, but there is no runtime validation that all bound IDs are populated correctly. Holes in the designated array would alias to reset index 0.
- Study notes: the table spans many media, DDR, PCIe, GPU, and security-related reset lines, so it effectively documents subsystem partitioning for the SoC.

## `sources/bpf-next/drivers/clk/rockchip/rst-rk3562.c`
Purpose: RK3562 reset ID to bit-position mapping across several CRU domains.

- Important symbols: multiple offset macros (`RK3562_CRU_RESET_OFFSET`, `RK3562_PMU0CRU_RESET_OFFSET`, `RK3562_PMU1CRU_RESET_OFFSET`, `RK3562_DDRCRU_RESET_OFFSET`, `RK3562_SUBDDRCRU_RESET_OFFSET`, `RK3562_PERICRU_RESET_OFFSET`) flatten different register banks into one logical lookup table; `rk3562_rst_init()` registers the table.
- Dependencies: RK3562 reset DT bindings and the generic Rockchip soft-reset layer.
- Integration role: allows one reset controller instance to address resets spanning core, PMU, DDR, sub-DDR, and peripheral CRUs by using encoded offsets.
- Risks: the `base * 4 + reg * 16 + bit` encoding is subtle but essential; mistakes in the bank multiplier would shift entire reset ranges. As with the other tables, array holes would silently map to zero.
- Study notes: this file is a good example of how Rockchip collapses multi-CRU hardware layouts into a single logical reset namespace.

## `sources/bpf-next/drivers/clk/rockchip/rst-rk3576.c`
Purpose: RK3576 multi-domain reset mapping for the generic soft-reset controller.

- Important symbols: macros for the main CRU plus `PHP`, `SECURENS`, and `PMU1` CRUs; `rk3576_register_offset[]`; `rk3576_rst_init()`.
- Dependencies: `dt-bindings/reset/rockchip,rk3576-cru.h` and `rockchip_register_softrst_lut()`.
- Integration role: exposes a large, cross-domain reset space covering audio, bus, DDR, NPU, storage, display, GPU, and PMU-side PHY blocks.
- Risks: the table is dense and hardware-specific; comments such as subsystem grouping are the only guardrails. Mis-encoded bank bases would be hard to diagnose because the generic reset layer only sees flattened indices.
- Study notes: this mapping shows how much logic moved into auxiliary CRUs on RK3576, especially around PHY/PMU-side display and USB blocks.

## `sources/bpf-next/drivers/clk/rockchip/rst-rk3588.c`
Purpose: RK3588 reset lookup table spanning the main CRU and auxiliary PHP/secure/PMU1 CRUs.

- Important symbols: `RK3588_*_RESET_OFFSET()` macros, `rk3588_register_offset[]`, and `rk3588_rst_init()`.
- Dependencies: RK3588 reset bindings and the generic soft-reset backend.
- Integration role: provides the reset-controller mapping for a very large SoC with many graphics/media/IO/security domains.
- Risks: several entries are annotated `// missing in TRM`, which signals deliberate reliance on extra knowledge outside the public register comments. That increases maintenance risk and makes binding/TRM drift harder to audit. Sparse designated-array caveats still apply.
- Study notes: the file doubles as a subsystem inventory for RK3588; the breadth of resets explains why a lookup-table approach is used instead of a simple contiguous bank model.

## `sources/bpf-next/drivers/clk/rockchip/rst-rv1126b.c`
Purpose: RV1126B reset lookup table covering all CRU partitions used by the clock driver.

- Important symbols: per-domain offset macros (`TOPCRU_RESET_OFFSET`, `BUSCRU_RESET_OFFSET`, `PERICRU_RESET_OFFSET`, `CORECRU_RESET_OFFSET`, `PMUCRU_RESET_OFFSET`, `PMU1CRU_RESET_OFFSET`, `DDRCRU_RESET_OFFSET`, `SUBDDRCRU_RESET_OFFSET`, `VICRU_RESET_OFFSET`, `VEPUCRU_RESET_OFFSET`, `NPUCRU_RESET_OFFSET`, `VDOCRU_RESET_OFFSET`, `VCPCRU_RESET_OFFSET`), `rv1126b_register_offset[]`, and `rv1126b_rst_init()`.
- Dependencies: `dt-bindings/reset/rockchip,rv1126b-cru.h` and the generic soft-reset registration helper.
- Integration role: paired directly with `clk-rv1126b.c`; it exposes reset lines matching the same domain breakdown used by the RV1126B clock tree.
- Risks: the encoded offsets depend on the exact CRU base layout defined in `clk.h`; a mismatch between those base constants and the reset table would corrupt addressing globally. As elsewhere, designated-array holes would alias to entry 0.
- Study notes: the domain grouping mirrors the clock file almost exactly, which makes cross-referencing clock and reset ownership straightforward.

## `sources/bpf-next/drivers/clk/rockchip/softrst.c`
Purpose: generic Rockchip software-reset controller implementation.

- Important symbols: `struct rockchip_softrst` stores the lookup table, register base, geometry, flags, and lock; `rockchip_softrst_assert()` and `rockchip_softrst_deassert()` perform the writes; `rockchip_register_softrst_lut()` allocates and registers the controller.
- Configuration/mechanics: supports two write modes. With `ROCKCHIP_SOFTRST_HIWORD_MASK`, each register controls 16 resets and writes upper-half mask bits; otherwise it does locked read-modify-write with 32 resets per register.
- Dependencies: kernel reset-controller framework and Rockchip table setup from the SoC-specific `rst-*.c` files.
- Integration role: this is the common execution engine behind all Rockchip reset lookup tables in this subset.
- Risks: there is no explicit bounds check on `id` before indexing `lut` or computing the bank, so correctness relies on DT bindings and table size. Lookup-table holes map to zero because the code treats all entries as valid numeric indices.
- Study notes: the `num_per_reg` switch explains why the SoC tables encode `reg * 16 + bit` for hiword-mask hardware.

## `sources/bpf-next/drivers/clk/samsung/Kconfig`
Purpose: Kconfig menu for Samsung clock-controller drivers.

- Important symbols/configuration: `COMMON_CLK_SAMSUNG` is the umbrella option; SoC-specific options select individual drivers; `EXYNOS_ACPM_CLK` enables the ACPM-firmware-controlled clock driver; `TESLA_FSD_COMMON_CLK` is gated behind both Samsung common clocks and ARM64 Exynos support.
- Dependencies: mostly `OF`, architecture symbols, and for ACPM clocks `EXYNOS_ACPM_PROTOCOL || (COMPILE_TEST && !EXYNOS_ACPM_PROTOCOL)`.
- Integration role: controls which Samsung clock objects in `drivers/clk/samsung/Makefile` are built.
- Risks: compile-test visibility can hide platform-only dependencies until runtime. The ACPM option intentionally allows compile testing without the protocol enabled, so build coverage is broader than runtime coverage.
- Study notes: the comment at the top is important context: newer Exynos platforms are expected to select `COMMON_CLK_SAMSUNG` rather than independent legacy options.

## `sources/bpf-next/drivers/clk/samsung/Makefile`
Purpose: build rules for Samsung clock drivers.

- Important symbols/configuration: base Samsung clock core objects are `clk.o`, `clk-pll.o`, and `clk-cpu.o` under `CONFIG_COMMON_CLK`; SoC objects are gated by their Kconfig symbols; `clk-acpm.o` is built under `CONFIG_EXYNOS_ACPM_CLK`.
- Dependencies: directly mirrors the Kconfig symbols from `Kconfig`.
- Integration role: materializes the Samsung clock-driver matrix at build time.
- Risks: minimal logic here; the main maintenance risk is keeping object lists synchronized with Kconfig additions. Shared files like `clk-exynos5-subcmu.o` being selected from multiple configs is intentional but worth noticing when tracing link composition.
- Study notes: this file is the fastest way to confirm which source file backs a given Kconfig symbol.

## `sources/bpf-next/drivers/clk/samsung/clk-acpm.c`
Purpose: Samsung ACPM-backed clock provider that delegates rate control to firmware via the Exynos ACPM protocol.

- Important symbols: `struct acpm_clk` wraps `clk_hw` plus ACPM handle and clock ID; `gs101_acpm_clks[]` names the exported clocks; `acpm_clk_ops` forwards `recalc_rate` and `set_rate` into `handle->ops.dvfs_ops`; `acpm_clk_probe()` allocates a onecell provider and registers each ACPM clock.
- Dependencies: common clock framework, Samsung ACPM protocol API (`linux/firmware/samsung/exynos-acpm-protocol.h`), platform driver core, and OF clock-provider registration.
- Integration role: exposes firmware-controlled DVFS clocks as Linux `clk_hw` objects, apparently for GS101-class Samsung systems.
- Risks: despite defining `struct acpm_clk_driver_data`, probe hardcodes `acpm_clk_gs101` instead of using match data, so the design is only partially generalized. The code assumes ACPM clock IDs are dense, zero-based, and gapless. `determine_rate()` does not modify `req`, so callers effectively optimistically request a rate and learn the actual value only after `recalc_rate()`.
- Study notes: there is no OF match table in the visible file; binding seems to rely on a platform device ID (`"gs101-acpm-clk"`) and a parent device node for ACPM handle lookup.
