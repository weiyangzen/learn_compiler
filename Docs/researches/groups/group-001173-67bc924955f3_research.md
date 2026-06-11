## `sources/bpf-next/drivers/clk/samsung/clk-exynos4.c`
Purpose: main Common Clock Framework driver for Exynos4210/4212/4412 top-level CMU. It defines the full clock tree with register offsets, parent-name groups, fixed/fixed-factor clocks, mux/divider/gate tables, PLL rate tables, CPU clock configs, and DT init hooks.

Important symbols/configuration:
- `enum exynos4_soc` and `enum exynos4_plls` drive SoC-specific registration paths.
- `exynos4_clk_regs`, `exynos4210_clk_save`, `exynos4x12_clk_save`, `src_mask_suspend*` define suspend/save policy.
- Large `PNAME(...)` sets encode parent topology; string names are the glue across mux/div/gate stages.
- `exynos4210_plls` and `exynos4x12_plls` select PLL implementations and optional 24 MHz rate tables.
- `e4210_armclk_d`, `e4212_armclk_d`, `e4412_armclk_d` feed `samsung_clk_register_cpu()` with CPU divider transitions.

Dependencies:
- Uses Samsung clock helpers from `clk.h` and CPU clock support from `clk-cpu.h`.
- Consumes DT clock IDs from `dt-bindings/clock/exynos4.h`.
- Uses OF helpers (`of_iomap`, `of_find_compatible_node`) and raw MMIO access.
- Depends on external fixed clocks matched by `ext_clk_match`.

Integration role:
- `exynos4_clk_init()` maps the CMU, registers external roots, synthesizes `fin_pll` from chipid `XOM[0]`, conditionally registers SoC-specific PLL/mux/div/gate/cpu clocks, installs suspend handlers, and exports the provider.
- `CLK_OF_DECLARE(...)` binds three compatibles to early boot init.
- `exynos4x12_core_down_clock()` programs idle downclock behavior for 4212/4412.

Risks:
- Clock topology is heavily string-coupled; a parent-name mismatch silently breaks downstream clocks.
- PLL rate tables are only attached for specific 24 MHz inputs; non-24 MHz boards rely on whatever default PLL behavior exists.
- `exynos4_get_xom()` falls back to 24 MHz `fin_pll` if lookup fails, which is safe-ish but can mask DT or chipid issues.
- Suspend/resume correctness depends on curated register lists; missing offsets would be hard to diagnose.

Study notes:
- Read `exynos4_clk_init()` first; it shows the registration order constraints.
- The SoC split is mostly data-driven: common CMU first, then `exynos4210` vs `exynos4x12` overlays.
- CPU clocks are not ordinary dividers here; they use dedicated transition tables and alternate parents.

## `sources/bpf-next/drivers/clk/samsung/clk-exynos4412-isp.c`
Purpose: runtime PM-aware clock driver for the Exynos4412 ISP power-domain CMU, separated from the main Exynos4 clock file because the ISP registers live in a power-gated block.

Important symbols/configuration:
- ISP-local registers: `E4X12_DIV_ISP0`, `E4X12_DIV_ISP1`, `E4X12_GATE_ISP0`, `E4X12_GATE_ISP1`.
- `CLKS_NR_ISP` sizes the clock provider to ISP-specific IDs.
- `exynos4x12_isp_div_clks` defines ISP and MCUISP dividers.
- `exynos4x12_isp_gate_clks` exposes functional and SMMU gates for ISP subblocks.
- `exynos4x12_clk_isp_save` plus `exynos4x12_save_isp` support suspend/resume register preservation.

Dependencies:
- Uses Samsung clock core helpers from `clk.h`.
- Uses platform driver, OF matching, and runtime PM APIs.
- Clock IDs come from `dt-bindings/clock/exynos4.h`.

Integration role:
- `exynos4x12_isp_clk_probe()` ioremaps the ISP resource, allocates save-state storage, creates a local `samsung_clk_provider`, enables runtime PM long enough to touch registers, registers ISP dividers/gates, and adds the OF provider.
- `exynos4x12_isp_pm_ops` routes runtime suspend/resume through explicit save/restore and late system sleep through `pm_runtime_force_*`.
- `core_initcall` registers the platform driver after the main clock framework is available.

Risks:
- Probe does `pm_runtime_get_sync(dev)` but does not inspect its return value.
- Save-state storage is global (`exynos4x12_save_isp`), so the design assumes a single instance.
- Parent clock names such as `"aclk200"` and `"aclk400_mcuisp"` must already exist from the main Exynos4 provider.

Study notes:
- This file is a good example of domain-local CMU registration layered on top of a global clock tree.
- The separation between bus/functional gates and serial/I2C/PWM/WDT gates mirrors the ISP firmware/control CPU split.

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5-subcmu.c`
Purpose: shared infrastructure for Exynos5 sub-CMUs whose clocks belong to power-domain child devices rather than the always-on main CMU.

Important symbols/configuration:
- Global state: `ctx`, `cmu`, `nr_cmus`.
- `exynos5_subcmu_clk_save()` and `exynos5_subcmu_clk_restore()` snapshot masked register fields and force suspend-safe values.
- `exynos5_subcmu_defer_gate()` inserts `-EPROBE_DEFER` placeholders into the main lookup table before domain devices exist.
- `exynos5_subcmus_init()` seeds the global registry from a main clock driver.

Dependencies:
- Consumes `struct exynos5_subcmu_info` from `clk-exynos5-subcmu.h`.
- Uses Samsung registration helpers from `clk.h`.
- Depends on runtime PM, generic power domains, platform devices, and DT iteration.

Integration role:
- Main SoC clock drivers call `exynos5_subcmus_init()` very early.
- Later, `exynos5_clk_driver` scans `samsung,exynos4210-pd` nodes by `label` and spawns child `exynos5-subcmu` platform devices bound to those power domains.
- `exynos5_subcmu_probe()` temporarily sets `ctx->dev`, registers the sub-CMU dividers/gates against the shared provider, then clears it.

Risks:
- The file uses process-global mutable state, so it assumes one active Exynos5 clock provider.
- Matching power domains by DT `label` string is brittle.
- `exynos5_clk_register_subcmu()` ignores the return from `of_genpd_add_device()`.
- Shared-provider locking only wraps suspend/resume save/restore, not probe-time registration.

Study notes:
- This is the bridge between early `CLK_OF_DECLARE` registration and later power-domain-aware platform probing.
- The defer-lookup trick is important: consumers can resolve clock IDs even before subdomain clocks are materialized.

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5-subcmu.h`
Purpose: small public interface for Exynos5 sub-CMU support.

Important symbols/configuration:
- `struct exynos5_subcmu_reg_dump` stores register offset, forced suspend value, bitmask, and saved masked value.
- `struct exynos5_subcmu_info` describes each sub-CMU’s divider/gate tables, suspend register list, and power-domain label.
- `exynos5_subcmus_init()` is the only exported entry point.

Dependencies:
- Requires Samsung clock structure types (`samsung_div_clock`, `samsung_gate_clock`, `samsung_clk_provider`) from included users.

Integration role:
- Main Exynos5 clock drivers construct static `exynos5_subcmu_info` objects and pass them into `exynos5_subcmus_init()`.
- `clk-exynos5-subcmu.c` consumes these descriptors to build domain-local clock providers.

Risks:
- `pd_name` is plain text and must match DT `label`.
- The suspend format only supports masked save/restore, so more complex sequencing would need extra logic elsewhere.

Study notes:
- This header is intentionally narrow; almost all behavior lives in the `.c` helper and SoC-specific static data.

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5250.c`
Purpose: top-level clock driver for Exynos5250, including PLLs, top/peripheral/media clocks, CPU clock tables, suspend support, and DISP sub-CMU handoff.

Important symbols/configuration:
- Large register-offset block covers CPU, TOP, FSYS, DISP, CDREX, ACP, and ISP gates.
- `exynos5250_clk_regs` enumerates registers saved over suspend.
- `exynos5250_plls` binds seven PLLs to implementations; `*_24mhz_tbl` populate rate tables when `fin_pll` or `mout_vpllsrc` is 24 MHz.
- `exynos5250_mux_clks`, `exynos5250_div_clks`, `exynos5250_gate_clks` define the main tree.
- `exynos5250_disp_subcmu` plus `exynos5250_subcmus[]` define the only subdomain CMU in this file.

Dependencies:
- Uses `clk.h`, `clk-cpu.h`, and `clk-exynos5-subcmu.h`.
- Consumes clock IDs from `dt-bindings/clock/exynos5250.h`.
- Uses OF mapping and the Samsung CCF helpers.

Integration role:
- `exynos5250_clk_init()` maps the CMU, registers fixed external input `fin_pll`, adds a pre-PLL mux for `mout_vpllsrc`, conditionally attaches PLL rate tables, registers all clock classes, programs `PWR_CTRL1/2` idle behavior, installs sleep save/restore, initializes sub-CMUs, and publishes the provider.
- `CLK_OF_DECLARE_DRIVER` makes this an early boot clock source.
- DISP clocks under a power domain are delegated to the generic Exynos5 sub-CMU framework.

Risks:
- Many downstream gates depend on string parents such as `"mout_aclk266_gscl_sub"` or `"div_aclk66"`; registration order matters.
- `PWR_CTRL1/2` are written unconditionally from the clock driver, so bootloader-programmed policy is overwritten.
- PLL rate tables are conditional on exact parent rates; mismatched board oscillators reduce explicit rate coverage.

Study notes:
- The file is mostly data tables; the real control flow is concentrated in `exynos5250_clk_init()`.
- Compare its sub-CMU setup with `clk-exynos5-subcmu.c` to understand how domain clocks are split out.

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5260.c`
Purpose: multi-CMU clock description for Exynos5260. One source file defines many separate CMU providers (`AUD`, `DISP`, `EGL`, `FSYS`, `G2D`, `G3D`, `GSCL`, `ISP`, `KFC`, `MFC`, `MIF`, `PERI`, `TOP`) and registers each through `CLK_OF_DECLARE`.

Important symbols/configuration:
- `CLKS_NR_*` constants size each domain’s local clock ID space from DT bindings.
- Shared PLL tables: `pll2550_24mhz_tbl` for most PLLs, `pll2650_24mhz_tbl` for `AUD_PLL`.
- Each CMU block follows the same pattern: `*_clk_regs`, `PNAME(...)`, mux/div/gate/pll arrays, `struct samsung_cmu_info`, init function.
- `top_cmu` is the hub: it defines fixed-rate PHY clocks, top PLLs, cross-domain muxes/dividers, and feeds many downstream domain-local names.
- Domain CMUs such as `aud_cmu`, `disp_cmu`, `gscl_cmu`, `isp_cmu`, `peri_cmu` mostly consume names produced by `top_cmu`.

Dependencies:
- Uses register definitions from `clk-exynos5260.h`, Samsung helpers from `clk.h`, and PLL helpers from `clk-pll.h`.
- Consumes clock IDs from `dt-bindings/clock/exynos5260-clk.h`.

Integration role:
- Every `CLK_OF_DECLARE` creates an independent OF clock provider for one CMU node.
- Top-level outputs like `dout_aclk_*`, `mout_*`, and fixed PHY clocks are intended to be referenced by child CMUs through string parent names.
- CPU-like clusters (`EGL`, `KFC`) are modeled as CMUs with PLLs and dividers but no `clk-cpu.h` transition tables in this visible subset.

Risks:
- This file is extremely string-name dependent; cross-CMU parent typos are hard to catch at compile time.
- Registration success depends on DT instantiating CMU nodes in a workable order.
- A few parent assignments are visually surprising, e.g. `PERI_SCLK_SPDIF` is gated from `"dout_sclk_peri_spi0_b"` rather than a SPDIF-named path, which is worth validating.
- The monolithic file makes review harder because inter-domain dependencies are spread across hundreds of symbols.

Study notes:
- Read `top_cmu` first; most other CMUs consume clocks it creates.
- The repeated `samsung_cmu_register_one(np, &...);` pattern makes this a catalog of declarative clock domains rather than a single procedural driver.
- `*_clk_regs` arrays are important for suspend/debug coverage; they show which registers each domain considers stateful.

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5260.h`
Purpose: register map header for all Exynos5260 CMUs referenced by `clk-exynos5260.c`.

Important symbols/configuration:
- Defines per-domain `MUX_SEL_*`, `MUX_ENABLE_*`, `MUX_STAT_*`, `DIV_*`, `EN_*`, PLL control, and assorted special-purpose registers.
- Organized by CMU block comments: `AUD`, `DISP`, `EGL`, `FSYS`, `G2D`, `G3D`, `GSCL`, `ISP`, `KFC`, `MFC`, `MIF`, `PERI`, `TOP`.

Dependencies:
- Included by `clk-exynos5260.c`; values are consumed directly by Samsung CCF table macros.

Integration role:
- Acts as the hardware ABI for the Exynos5260 clock driver.
- The `*_clk_regs` save lists in the `.c` file are built from these offsets.

Risks:
- Any offset mistake corrupts MMIO programming across the whole CMU.
- Similar naming across domains (`MUX_SEL_*`, `EN_IP_*`) makes copy/paste errors plausible.
- Some names encode typos from hardware/manual conventions, e.g. `EN_IP_MIF_SECURE_INTEMEM`; callers must use the exact macro.

Study notes:
- This header is most useful when cross-checking which domain owns a given register referenced in `clk-exynos5260.c`.
- The presence of `MUX_ENABLE`, `MUX_STAT`, and `DIV_STAT` registers shows the hardware supports handshake/status paths even if the visible code mostly programs select/div registers.

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5410.c`
Purpose: compact Exynos5410 clock driver covering a smaller subset of the SoC clock tree: PLLs, CPU/KFC mux/div clocks, FSYS/PERIC clocks, and selected gates.

Important symbols/configuration:
- `exynos5410_mux_clks`, `exynos5410_div_clks`, `exynos5410_gate_clks` define the supported slice of the clock topology.
- `exynos5410_plls` binds six PLLs; only `epll` gets a visible 24 MHz rate table (`exynos5410_pll2550x_24mhz_tbl`).
- `CLKS_NR` is fixed at `512`, unlike the ID-derived sizing used in newer files.
- Parent groups such as `group2_p`, `mpll_bpll_p`, and `sclk_mpll_bpll_p` build MMC/UART/USB source selection.

Dependencies:
- Uses Samsung clock helpers from `clk.h`.
- Consumes clock IDs from `dt-bindings/clock/exynos5410.h`.
- Reads the first DT input clock with `of_clk_get(np, 0)` to decide whether to attach the EPLL rate table.

Integration role:
- `exynos5410_clk_init()` optionally installs the EPLL rate table for a 24 MHz oscillator, registers a single `samsung_cmu_info`, and exposes the provider via `CLK_OF_DECLARE`.
- The implementation is entirely data-driven; there is no explicit MMIO mapping in this visible file because `samsung_cmu_register_one()` handles it.

Risks:
- Coverage is partial by construction; only clocks listed in the tables are modeled.
- Gate parents such as `"aclk200_fsys"` rely on other registered names being present and spelled correctly.
- Using a hardcoded `CLKS_NR` can waste ID space and hides whether the bound matches the actual last ID.

Study notes:
- This file is a simpler reference than Exynos5420/5260 for understanding Samsung CCF table style.
- Compare its minimal init path with `clk-exynos4.c` to see the difference between `samsung_cmu_register_one()` and the more manual `samsung_clk_init()` flow.

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5420.c`
Purpose: main clock driver for Exynos5420 and Exynos5800, including top-level PLLs, large shared mux/div/gate tables, CPU/KFC clocks, suspend handling, and multiple power-domain sub-CMUs.

Important symbols/configuration:
- `enum exynos5x_soc` selects 5420 vs 5800 data overlays.
- `exynos5x_clk_regs`, `exynos5800_clk_regs`, and `exynos5420_set_clksrc` define suspend save/forced-mask behavior.
- Shared clock topology lives in `exynos5x_mux_clks`, `exynos5x_div_clks`, `exynos5x_gate_clks`; SoC-specific additions are layered via `exynos5420_*` and `exynos5800_*`.
- `exynos5x_plls` covers 11 PLLs; rate tables are attached conditionally for 24 MHz input, with a special `exynos5422_bpll_rate_table` used on the 5800 path.
- `exynos5x_*_subcmu` descriptors split DISP/GSC/G3D/MFC/MSCL and MAU domain clocks into power-domain-managed providers.
- `exynos5420_cpu_clks` / `exynos5800_cpu_clks` define EGL and KFC cluster frequency transition tables.

Dependencies:
- Uses `clk.h`, `clk-cpu.h`, and `clk-exynos5-subcmu.h`.
- Consumes clock IDs from `dt-bindings/clock/exynos5420.h`.
- Uses OF mapping, fixed external clock registration, and Samsung suspend helpers.

Integration role:
- `exynos5x_clk_init()` maps the CMU, registers external/fixed/fixed-factor/PLL clocks, adds shared and SoC-specific mux/div/gate tables, registers CPU clocks, installs extended sleep handling, initializes the appropriate sub-CMU list, force-enables key top-path clocks, and exports the provider.
- `CLK_OF_DECLARE_DRIVER` binds separate compatibles for `exynos5420` and `exynos5800`.
- `clk_prepare_enable()` is used to keep `CLK_MOUT_SW_ACLK_G3D` and `CLK_MOUT_BPLL` always on for bus and DRAM stability.

Risks:
- The topology is very large and highly string-coupled; ordering and spelling errors have broad blast radius.
- Suspend support mixes generic register save with forced source masks and domain-specific sub-CMU save rules; omissions would be subtle.
- Permanent enables for G3D-top and BPLL are intentional but make power/debug behavior less obvious.
- 5800-specific clock paths rely on many extra fixed-factor and mux aliases (`ff_dout_spll2`, `mout_user_*`) that must stay internally consistent.

Study notes:
- Start with `exynos5x_clk_init()` to understand the registration sequence, then inspect `exynos5x_subcmus`/`exynos5800_subcmus`.
- The file demonstrates three layers of composition: shared base data, SoC-specific overlays, and power-domain sub-CMUs.
- CPU clocks here are cluster-specific (`armclk`, `kfcclk`) and distinct from ordinary domain clocks.
