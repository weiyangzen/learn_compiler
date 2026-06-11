## `sources/bpf-next/drivers/clk/mvebu/kirkwood.c`
- Purpose: early clock init for Marvell Kirkwood-family SoCs; derives core clocks from sample-at-reset (SAR) bits, registers gate clocks, and exposes one muxed `"powersave"` clock from the gating block.
- Important symbols: SAR decode macros (`SAR_KIRKWOOD_CPU_FREQ`, `SAR_KIRKWOOD_L2_RATIO`), SoC-specific freq tables, `kirkwood_get_*`/`mv88f6180_get_*` helpers, `coreclk_soc_desc` instances, `kirkwood_gating_desc`, `kirkwood_mux_desc`, and `CLK_OF_DECLARE(...)` entries.
- Dependencies: Linux CCF APIs, OF helpers, MMIO via `readl()`, and mvebu-specific helpers from `"common.h"` (`mvebu_coreclk_setup`, `mvebu_clk_gating_setup`, `ctrl_gating_lock`).
- Integration role: bridges DT compatibles (`marvell,kirkwood-core-clock`, `marvell,mv88f6180-core-clock`, `marvell,mv98dx1135-core-clock`) to runtime clock topology; also locates sibling `"marvell,kirkwood-gating-clock"` node and attaches gates/muxes there.
- Risks: unsupported SAR values map to `0` frequencies or `{0,1}` ratios with no explicit failure path; `kirkwood_clk_muxing_setup()` leaks/keeps mapped base intentionally after provider registration and only partially unwinds on errors; mux lookup keys on `mux->shift`, so DT clock spec must match register bit positions exactly.
- Study notes: three SoC variants differ only in TCLK/CPU/ratio decode policy; `mv88f6180` fixes CPU:L2 at 1:2, while `mv98dx1135` hardcodes TCLK to 166.666667 MHz.

## `sources/bpf-next/drivers/clk/mvebu/mv98dx3236.c`
- Purpose: clock driver for MV98DX3236 and closely related 98DX4251, deriving CPU/DDR/MPLL relationships from SAR1 and registering a small gate bank.
- Important symbols: `SAR1_MV98DX3236_CPU_DDR_MPLL_FREQ_OPT`, per-SoC frequency/ratio tables, `mv98dx3236_get_cpu_freq()`, `mv98dx3236_get_clk_ratio()`, `mv98dx3236_core_clocks`, `mv98dx3236_gating_desc`.
- Dependencies: common mvebu core clock/gating helpers, OF machine compatibility checks, MMIO reads from SAR register.
- Integration role: DT-compatible `"marvell,mv98dx3236-core-clock"` initializes core clocks; a separate `"marvell,mv98dx3236-gating-clock"` node is optional for peripheral gate registration.
- Risks: logic depends on global `of_machine_is_compatible()` rather than only the clock node compatible; unsupported SAR selections print an error but still return `0`, which can propagate invalid rates.
- Study notes: same SAR field encodes three domains at once, so the driver models DDR/MPLL as ratios against CPU rather than independent decode paths.

## `sources/bpf-next/drivers/clk/mvebu/orion.c`
- Purpose: compact early-init clock support for several Orion SoCs (5181/5182/5281/6183), all exposing CPU, TCLK, and one derived `"ddrclk"` ratio.
- Important symbols: per-SoC SAR bit defines and triplets of `get_tclk_freq`, `get_cpu_freq`, `get_clk_ratio`, plus one `coreclk_soc_desc` and `CLK_OF_DECLARE()` per SoC.
- Dependencies: mvebu core clock setup helper, OF early clock declaration, MMIO SAR reads.
- Integration role: each compatible (`marvell,mv88f5181-core-clock`, etc.) installs a small core clock tree without separate gate or mux registration.
- Risks: unsupported SAR encodings silently return `0` rates; ratio functions ignore `id` because only one ratio exists, so interface correctness relies on `orion_coreclk_ratios` staying single-entry.
- Study notes: implementation is intentionally repetitive, with each SoC hardcoding its own valid SAR options rather than sharing tables.

## `sources/bpf-next/drivers/clk/mxs/Makefile`
- Purpose: build manifest for Freescale/NXP MXS clock support.
- Important symbols/configuration: unconditional common objects (`clk.o`, `clk-pll.o`, `clk-ref.o`, `clk-div.o`, `clk-frac.o`, `clk-ssp.o`) plus SoC-specific `clk-imx23.o`/`clk-imx28.o` under `CONFIG_SOC_IMX23` and `CONFIG_SOC_IMX28`.
- Dependencies: Kconfig-selected SoC options determine whether the platform init files are linked.
- Integration role: separates reusable MXS clock primitives from SoC clock tree descriptions.
- Risks: none in logic; build coverage depends on the two SoC config symbols.
- Study notes: the common primitives are shared by both i.MX23 and i.MX28 initializers.

## `sources/bpf-next/drivers/clk/mxs/clk-div.c`
- Purpose: wraps the generic `clk_divider` with MXS-specific post-write busy-bit waiting.
- Important symbols: `struct clk_div`, `clk_div_set_rate()`, exported constructor `mxs_clk_div()`, shared `clk_div_ops`.
- Dependencies: generic `clk_divider_ops`, `mxs_clk_wait()` from `clk.c`, global `mxs_lock`, CCF registration APIs.
- Integration role: used heavily by SoC initializers for integer divider stages where hardware asserts a busy bit after reprogramming.
- Risks: constructor always sets `CLK_DIVIDER_ONE_BASED`; unsuitable for zero-based divider fields; if underlying `set_rate` succeeds but busy never clears, rate change reports timeout after register write has already landed.
- Study notes: recalc/determine delegate directly to generic divider ops, so only set-rate semantics differ from stock divider clocks.

## `sources/bpf-next/drivers/clk/mxs/clk-frac.c`
- Purpose: implements an adjustable fractional divider clock with a hardware busy bit.
- Important symbols: `struct clk_frac`, `clk_frac_recalc_rate()`, `clk_frac_determine_rate()`, `clk_frac_set_rate()`, `mxs_clk_frac()`.
- Dependencies: raw MMIO access, `mxs_lock`, `mxs_clk_wait()`, 64-bit division helpers (`do_div`).
- Integration role: used for SAIF clocks on i.MX23/i.MX28 where output is `parent * div / 2^width`.
- Risks: width-based masks use `(1 << width)` and assume width is small enough for `u32`; rounding in `determine_rate()` is manual and may not exactly mirror hardware truncation for all edge cases.
- Study notes: unlike a conventional divider, bigger field values increase output rate; zero divisor is explicitly rejected.

## `sources/bpf-next/drivers/clk/mxs/clk-imx23.c`
- Purpose: full i.MX23 clock tree bring-up, including misc boot-time register fixes, PLL/ref/mux/div/gate registration, and OF provider export.
- Important symbols: register offset macros, `clk_misc_init()`, `enum imx23_clk`, `clks[]`, `clks_init_on[]`, `mx23_clocks_init()`.
- Dependencies: MXS helper constructors from `clk.h`, DIGCTRL and CLKCTRL MMIO regions from DT, CCF onecell provider.
- Integration role: creates the platform clock graph rooted at `"ref_xtal"`/`"pll"` and turns on essential clocks (`cpu`, `hbus`, `xbus`, `emi`, `uart`) after registration.
- Risks: error handling aborts on first failed clock registration without cleanup; `WARN_ON(!clkctrl)` / `WARN_ON(!digctrl)` do not stop execution, so later dereferences assume mappings succeeded.
- Study notes: the init sequence also programs functional defaults, notably SAIF frac mode and `ref_io` tuning for SSP throughput.

## `sources/bpf-next/drivers/clk/mxs/clk-imx28.c`
- Purpose: i.MX28 clock tree setup, broader than i.MX23 with multiple PLLs, more SSP/SAIF instances, ENET/PTP, USB PHYs, and clkdev export for `enet_out`.
- Important symbols: `mxs_saif_clkmux_select()`, `clk_misc_init()`, `enum imx28_clk`, `mx28_clocks_init()`, `clks_init_on[]`.
- Dependencies: same MXS helper layer plus `clkdev.h` for `clk_register_clkdev()`, DIGCTRL/CLKCTRL DT mappings, common CCF onecell provider.
- Integration role: registers the full SoC tree under `"fsl,imx28-clkctrl"` and exposes one named clkdev mapping for Ethernet output consumers.
- Risks: same weak mapping/error handling as i.MX23; `mxs_saif_clkmux_select()` mutates global DIGCTRL state outside the CCF graph, so callers must coordinate with clock topology assumptions.
- Study notes: FRAC0 is tuned so `ref_io0`/`ref_io1` default to 288 MHz, reflecting a board-support policy embedded in clock init.

## `sources/bpf-next/drivers/clk/mxs/clk-pll.c`
- Purpose: fixed-rate PLL clock wrapper with explicit power and gate control bits.
- Important symbols: `struct clk_pll`, `clk_pll_prepare()/unprepare()`, `clk_pll_enable()/disable()`, `clk_pll_recalc_rate()`, `mxs_clk_pll()`.
- Dependencies: MMIO `SET`/`CLR` register convention, 10 µs settle delay on power-up, CCF registration.
- Integration role: forms the root programmable-but-rate-fixed PLL nodes used by the MXS SoC clock trees.
- Risks: no lock polling beyond fixed `udelay(10)`; rate is static constructor data, so hardware retuning outside the driver is invisible.
- Study notes: power control and output gate are separate; `.prepare` powers the PLL, `.enable` ungates bit 31.

## `sources/bpf-next/drivers/clk/mxs/clk-ref.c`
- Purpose: PLL-derived reference clocks sharing a packed register format with gate and fractional divisor per lane.
- Important symbols: `struct clk_ref`, `clk_ref_enable()/disable()`, rate formula in `clk_ref_recalc_rate()`, `mxs_clk_ref()`.
- Dependencies: `mxs_lock`, MMIO packed fields, generic CCF rate negotiation.
- Integration role: provides intermediate `"ref_*"` clocks (`ref_cpu`, `ref_emi`, etc.) that feed later mux/divider stages.
- Risks: assumes divisor range 18..35 and no zero handling in recalc; if hardware contains an unexpected smaller value, division by zero/garbage is possible.
- Study notes: divisor encoding is inverse-style: output = parent * 18 / frac; higher `frac` lowers rate.

## `sources/bpf-next/drivers/clk/mxs/clk-ssp.c`
- Purpose: helper for runtime SSP serial clock programming, not a CCF clock provider.
- Important symbols: `mxs_ssp_set_clk_rate(struct mxs_ssp *ssp, unsigned int rate)`.
- Dependencies: `struct mxs_ssp` and register macros from `linux/spi/mxs-spi.h`, current parent rate via `clk_get_rate()`, direct register writes to SSP timing register.
- Integration role: peripheral driver helper that derives a hardware-specific `(clock_divide, clock_rate)` pair from the SSP module input clock.
- Risks: best-fit search is bounded (`clock_divide <= 254`, `clock_rate <= 255`) and falls back to logging only; no locking around timing register updates is visible here.
- Study notes: achieved `ssp->clk_rate` may differ from requested rate; implementation prefers the first valid divider pair found.

## `sources/bpf-next/drivers/clk/mxs/clk.c`
- Purpose: shared low-level utility/state for MXS clocks.
- Important symbols: global `DEFINE_SPINLOCK(mxs_lock)` and `mxs_clk_wait()`.
- Dependencies: jiffies-based timeout helpers and MMIO reads.
- Integration role: all writable MXS clock primitives use the shared lock and busy-bit wait helper.
- Risks: busy wait is polling-only with 10 ms timeout and no backoff; assumes the target register exposes the busy flag in the same register being written.
- Study notes: this file is intentionally tiny but central to write serialization semantics.

## `sources/bpf-next/drivers/clk/mxs/clk.h`
- Purpose: internal MXS clock helper API and small constructor wrappers around generic CCF registrations.
- Important symbols/configuration: `SET`/`CLR` offsets, `mxs_lock`, `mxs_clk_wait()`, constructors for PLL/ref/div/frac, and inline wrappers for fixed/gate/mux/fixed-factor clocks.
- Dependencies: generic CCF APIs and `spinlock_t`.
- Integration role: common abstraction layer consumed by `clk-imx23.c` and `clk-imx28.c`.
- Risks: helper wrappers bake in policy flags such as `CLK_SET_RATE_PARENT`, `CLK_SET_RATE_NO_REPARENT`, and `CLK_GATE_SET_TO_DISABLE`; callers inherit those semantics implicitly.
- Study notes: this header captures the MXS register convention where sideband `SET` and `CLR` addresses live at fixed offsets from the base register.

## `sources/bpf-next/drivers/clk/nuvoton/Kconfig`
- Purpose: Kconfig entry points for Nuvoton common clock support and MA35D1 driver selection.
- Important symbols/configuration: `COMMON_CLK_NUVOTON`, `CLK_MA35D1`, dependency on `ARCH_MA35 || COMPILE_TEST`, default enablement on `ARCH_MA35`.
- Dependencies: architecture config symbols gate availability.
- Integration role: controls whether the Nuvoton clock objects in the sibling Makefile are built.
- Risks: `CLK_MA35D1` only appears inside `if COMMON_CLK_NUVOTON`, so tests must enable both layers.
- Study notes: no tristates; this is built-in only clock support.

## `sources/bpf-next/drivers/clk/nuvoton/Makefile`
- Purpose: build list for the MA35D1 clock controller implementation.
- Important symbols/configuration: all three objects (`clk-ma35d1.o`, `clk-ma35d1-divider.o`, `clk-ma35d1-pll.o`) are tied to `CONFIG_CLK_MA35D1`.
- Dependencies: `CLK_MA35D1` must be enabled.
- Integration role: splits the driver into controller assembly, ADC divider special-case, and PLL logic.
- Risks: none in logic; object granularity mirrors functional submodules.
- Study notes: all pieces are built together, not individually selectable.

## `sources/bpf-next/drivers/clk/nuvoton/clk-ma35d1-divider.c`
- Purpose: custom ADC divider clock for MA35D1, modeling a register where stored value is `(divider - 1)` and effective divisors are doubled.
- Important symbols: `struct ma35d1_adc_clk_div`, `ma35d1_clkdiv_*` ops, exported `ma35d1_reg_adc_clkdiv()`.
- Dependencies: generic divider helpers (`divider_recalc_rate`, `divider_determine_rate`, `divider_get_val`), devm allocation/registration, shared spinlock from caller.
- Integration role: used by the top-level MA35D1 driver for `adc_div`, where ordinary divider helpers are insufficient.
- Risks: `mask_bit` handling writes `data |= dclk->mask`, so constructor argument can force unrelated bits on every rate change; generated table makes actual divisor `2 * val`, which is subtle and easy to misuse.
- Study notes: table is synthesized at runtime from width, not static; stored register values are offset by one both on read and write.

## `sources/bpf-next/drivers/clk/nuvoton/clk-ma35d1-pll.c`
- Purpose: MA35D1 PLL implementation covering one SMIC-style PLL (`CAPLL`) and several multi-register PLLs with integer, fractional, or spread-spectrum modes.
- Important symbols: frequency limits (`PLL_FREF_*`, `PLL_FCLK_*`), register field macros, `struct ma35d1_clk_pll`, rate calculators, brute-force search `ma35d1_pll_find_closest()`, exported `ma35d1_reg_clk_pll()`.
- Dependencies: bitfield helpers, 64-bit math, DT clock IDs from `dt-bindings`, devm CCF registration.
- Integration role: supplies PLL clock HWs to the main MA35D1 controller; `CAPLL` and `DDRPLL` are exposed with fixed-rate ops, others support runtime reprogramming and prepare/unprepare.
- Risks: `ma35d1_clk_pll_determine_rate()` computes closest settings but then overwrites `req->rate` with current hardware rate, not the found closest candidate; this looks like a likely behavioral bug for rate negotiation. Brute-force search is O(INDIV * FBDIV * OUTDIV) and can be expensive, especially in fractional mode.
- Study notes: driver separates “find settings” from “compute current rate”; `PLL_CTL1_PD` is treated as power-down, with `prepare()` clearing it and `set_rate()` writing registers while still marking PD in `reg_ctl[1]` before later prepare.

## `sources/bpf-next/drivers/clk/nuvoton/clk-ma35d1.c`
- Purpose: main MA35D1 clock controller probe; instantiates the SoC’s fixed sources, PLLs, muxes, dividers, gates, and publishes a `clk_hw_onecell_data`.
- Important symbols: huge register-offset block, parent-data arrays for each mux family, helper wrappers (`ma35d1_clk_mux`, `ma35d1_clk_divider`, etc.), `ma35d1_get_pll_setting()`, `ma35d1_clocks_probe()`.
- Dependencies: platform MMIO resource mapping, DT property `"nuvoton,pll-mode"`, dt-binding indices from `nuvoton,ma35d1-clk.h`, helper submodules for PLL and ADC divider.
- Integration role: central assembler for the entire MA35D1 clock tree; uses `devm_of_clk_add_hw_provider()` to expose all indices to consumers.
- Risks: very large monolithic probe with many registrations and no explicit per-clock error checks, so a failed helper returning `ERR_PTR` may propagate into later parent relationships unnoticed until consumer lookup/use. `ma35d1_clk_divider_pow2()` passes `CLK_DIVIDER_POWER_OF_TWO` in the flags slot where registration flags are normally expected, which is correct for this API but easy to misread.
- Study notes: the design heavily uses `clk_parent_data` with firmware names, so DT/provider naming consistency is critical. PLL modes are configured from DT strings, one per PLL, before any clock registration.

## `sources/bpf-next/drivers/clk/nuvoton/clk-ma35d1.h`
- Purpose: private declarations for MA35D1-specific helper constructors.
- Important symbols: `ma35d1_reg_clk_pll()` and `ma35d1_reg_adc_clkdiv()`.
- Dependencies: opaque Linux types (`struct device`, `struct clk_hw`, `spinlock_t`) supplied by includers.
- Integration role: contracts between the top-level controller and its PLL/divider helper translation units.
- Risks: none in logic; narrow header surface keeps coupling low.
- Study notes: only special-case helpers are exported; generic gate/mux/div wrappers stay local to `clk-ma35d1.c`.

## `sources/bpf-next/drivers/clk/nxp/Makefile`
- Purpose: build manifest for NXP LPC clock drivers.
- Important symbols/configuration: LPC18xx CGU/CCU/CREG objects under `CONFIG_ARCH_LPC18XX`; monolithic LPC32xx clock driver under `CONFIG_ARCH_LPC32XX`.
- Dependencies: architecture config symbols.
- Integration role: keeps LPC18xx split by hardware block, LPC32xx as one larger translation unit.
- Risks: none in source logic.
- Study notes: no standalone Kconfig is shown here; build is architecture-driven.

## `sources/bpf-next/drivers/clk/nxp/clk-lpc18xx-ccu.c`
- Purpose: branch-clock driver for LPC18xx/LPC43xx CCU, exposing gate and optional read-only div-by-2 state per branch register.
- Important symbols: `clk_branches[]`, `lpc18xx_ccu_branch_clk_get()`, custom gate ops enforcing the documented disable sequence, `lpc18xx_ccu_register_branch_gate_div()`.
- Dependencies: DT clock offsets from `dt-bindings/clock/lpc18xx-ccu.h`, composite clock registration, OF provider with custom phandle lookup.
- Integration role: consumes base-clock names from DT `clock-names`, registers all matching downstream branch clocks, and resolves consumer requests by branch register offset.
- Risks: branch lookup depends on exact `clock-names` strings matching `base_name` in `clk_branches[]`; missing or mismatched names silently omit entire subtrees. Gate `.is_enabled()` refuses register access if parent/base clock is off to avoid hangs, which is correct but means status can read “disabled” when parent is simply unavailable.
- Study notes: bus branches become the parent for following siblings within the same base group, modeling hierarchical CCU layout.

## `sources/bpf-next/drivers/clk/nxp/clk-lpc18xx-cgu.c`
- Purpose: source/base clock generation driver for LPC18xx/LPC43xx CGU, covering source muxes, PLLs, integer dividers A-E, and base clocks.
- Important symbols: source/base name tables, source-selection tables, `lpc18xx_cgu_src_clk_divs[]`, `lpc18xx_cgu_base_clks[]`, PLL helpers for PLL0/PLL1, and the registration helpers for div/base/pll clocks.
- Dependencies: DT binding enums from `lpc18xx-cgu.h`, composite CCF APIs, OF parent name retrieval for the external oscillator.
- Integration role: establishes named source clocks (`irc`, `osc`, `pll*`, `idiv*`) and publishes base clocks through an OF onecell provider; CCU later consumes those base clock names.
- Risks: PLL0 support is restricted to post/pre dividers of 1 and warns otherwise; `determine_rate`/`set_rate` use manual formulas and limited retry loops, so unsupported configurations fail noisily. Arrays reserve slots for missing sources/bases using zeroed structs, so registration must tolerate holes.
- Study notes: this file models two layers: raw source clocks and consumer-facing base clocks. SAFE clock is mux-only and intentionally ungated.

## `sources/bpf-next/drivers/clk/nxp/clk-lpc18xx-creg.c`
- Purpose: 1 kHz / 32 kHz clock support backed by the LPC18xx/43xx configuration register block.
- Important symbols: `struct clk_creg_data`, `clk_creg_32k_*` prepare ops, `clk_creg_1k_recalc_rate()`, early init `lpc18xx_creg_clk_init()`, runtime probe `lpc18xx_creg_clk_probe()`.
- Dependencies: parent syscon regmap, OF/provider APIs, platform driver for late registration.
- Integration role: performs early registration of the 32 kHz source so dependents can resolve it during boot, then later adds the derived 1 kHz clock once the platform driver probes.
- Risks: 32 kHz prepare hardcodes `msleep(2500)` due to lack of status bits, so enable is very expensive. Probe registers the 1 kHz clock with `clk_register_creg_clk(NULL, ...)` rather than devm ownership.
- Study notes: this is a two-phase provider: early `CLK_OF_DECLARE_DRIVER` plus built-in platform driver to complete the clock set.

## `sources/bpf-next/drivers/clk/nxp/clk-lpc32xx.c`
- Purpose: comprehensive LPC32xx clock driver covering SCB clocks, PLLs, muxes, dividers, composite UART/PWM/SD/LCD clocks, DDRAM policy, and USB-controller-local clocks.
- Important symbols: large clock ID enum split between public/internal/subclock IDs, `clk_proto[]` declarative topology, multiple custom clock structs/ops (`lpc32xx_clk`, `lpc32xx_pll_clk`, `lpc32xx_usb_clk`, etc.), `clk_hw_proto[]`, `lpc32xx_clk_register()`, `lpc32xx_clk_init()`, `lpc32xx_usb_clk_init()`.
- Dependencies: SCB regmap, separate USB MMIO region, dt-binding indices from `lpc32xx-clock.h`, generic CCF plus many custom ops for PLL and mask-based clocks.
- Integration role: builds almost the entire SoC clock tree declaratively from metadata tables, publishes one provider for SCB clocks and another for USB-local clocks, and applies boot quirks/defaults (USB PLL to 48 MHz, force ARM/HCLK/VFP on, disable NAND clocks).
- Risks: complexity is high; many clocks are composites of custom sub-HWs, so parent/child ordering matters. `clk_hclk_pll_determine_rate()` and USB PLL search encode strict hardware constraints manually; mistakes there affect system-critical clocks. `lpc32xx_clk_div_quirk()` patches register state at boot to avoid zero/divider ambiguity, indicating hardware encoding hazards.
- Study notes: the file is a mini framework. Public clock topology lives in `clk_proto[]`, while `clk_hw_proto[]` supplies implementation objects and register semantics.

## `sources/bpf-next/drivers/clk/pistachio/Kconfig`
- Purpose: enablement knob for IMG Pistachio clock controllers.
- Important symbols/configuration: `COMMON_CLK_PISTACHIO`, depends on `MIPS || COMPILE_TEST`.
- Dependencies: platform architecture config.
- Integration role: gates building of the Pistachio clock objects.
- Risks: no per-block granularity; enabling the symbol brings all Pistachio clock code.
- Study notes: simple bool, no module support.

## `sources/bpf-next/drivers/clk/pistachio/Makefile`
- Purpose: build manifest for Pistachio common clock support.
- Important symbols/configuration: always builds `clk.o`, `clk-pll.o`, and `clk-pistachio.o` when the directory is selected.
- Dependencies: Kconfig symbol selection happens above this Makefile.
- Integration role: splits provider utilities, PLL implementation, and SoC-specific clock topology.
- Risks: none in source logic.
- Study notes: all pieces are mandatory for the Pistachio clock domain.

## `sources/bpf-next/drivers/clk/pistachio/clk-pistachio.c`
- Purpose: declarative top-level registration of Pistachio core, peripheral, system, and external-gate clock providers.
- Important symbols: `pistachio_gates[]`, `pistachio_divs[]`, `pistachio_muxes[]`, `pistachio_plls[]`, per-provider init functions (`pistachio_clk_init`, `pistachio_clk_periph_init`, `pistachio_cr_periph_init`, `pistachio_cr_top_init`), critical clock arrays.
- Dependencies: helper framework from local `clk.h`/`clk.c`, dt-binding enums from `pistachio-clk.h`, generic mux table registration for `debug_mux`.
- Integration role: maps multiple DT compatibles to separate providers, each with its own clock namespace size and register base, then force-enables critical clocks for CPU/system stability.
- Risks: clock topology is table-driven and string-linked; wrong parent names break registration silently except for `IS_ERR` warnings in provider registration. `debug_mux` uses a sparse table (`mux_debug_idx`) that must stay aligned with the parent list.
- Study notes: this file contains the topology, not the mechanics; most clocks are one-stage or two-stage mux/div/gate constructions rooted in locally declared names.

## `sources/bpf-next/drivers/clk/pistachio/clk-pll.c`
- Purpose: Pistachio PLL engine implementing two GF40LP PLL variants: fractional and LA integer.
- Important symbols: register field macros, operating bounds (`MIN_PFD`, `MIN_VCO_*`, `MAX_OUTPUT_*`), `struct pistachio_clk_pll`, mode helpers, `pll_get_params()`, variant-specific ops and `pll_register()`.
- Dependencies: MMIO access, rate tables supplied by topology code, generic CCF ops, 64-bit division helpers.
- Integration role: registers PLL clocks for the Pistachio providers; can operate fixed-rate if no rate table is supplied or programmable if a table exists.
- Risks: set-rate path only accepts exact matches from supplied rate tables, so runtime programmability is table-bounded. Warnings are emitted for out-of-range VCO/PFD/postdiv conditions, but programming may still proceed. Lock wait is unbounded busy-poll in `pll_lock()`.
- Study notes: fractional PLLs can switch between integer and fractional mode by toggling DSMPD/DACPD, while LA integer PLLs use a different register packing for postdivs.

## `sources/bpf-next/drivers/clk/pistachio/clk.c`
- Purpose: shared provider allocation and simple registration helpers for Pistachio mux/div/gate/fixed-factor clocks.
- Important symbols: `pistachio_clk_alloc_provider()`, `pistachio_clk_register_provider()`, `pistachio_clk_register_gate/mux/div/fixed_factor()`, `pistachio_clk_force_enable()`.
- Dependencies: OF MMIO mapping, CCF registration APIs, dynamic allocation.
- Integration role: infrastructure layer used by all Pistachio init functions to reduce repeated boilerplate.
- Risks: providers intentionally keep mapped base and allocated clock arrays for lifetime; failure paths only free allocations before registration, not after partial clock registration.
- Study notes: helper layer is intentionally thin; it does not abstract PLLs, which are handled separately in `clk-pll.c`.

## `sources/bpf-next/drivers/clk/pistachio/clk.h`
- Purpose: local data model and macros for describing Pistachio clocks and providers.
- Important symbols: descriptor structs/macros (`GATE`, `MUX`, `DIV`, `DIV_F`, `FIXED_FACTOR`, `PLL`, `PLL_FIXED`), `struct pistachio_pll_rate_table`, `enum pistachio_pll_type`, `struct pistachio_clk_provider`.
- Dependencies: generic `clk-provider.h`.
- Integration role: shared contract between topology code and helper/PLL implementations.
- Risks: topology arrays depend on string-based parent linkage and ID alignment with dt-bindings.
- Study notes: the descriptors are simple enough that most Pistachio clock topology is declarative data rather than imperative setup code.

## `sources/bpf-next/drivers/clk/pxa/Makefile`
- Purpose: build manifest for Marvell PXA clock support.
- Important symbols/configuration: common `clk-pxa.o` plus SoC-family files gated by `CONFIG_PXA25x`, `CONFIG_PXA27x`, `CONFIG_PXA3xx`.
- Dependencies: family config symbols.
- Integration role: separates generic CKEN/composite support from family-specific frequency logic.
- Risks: none in source logic.
- Study notes: `clk-pxa3xx.o` is referenced but not shown in this subset.

## `sources/bpf-next/drivers/clk/pxa/clk-pxa.c`
- Purpose: common PXA clock infrastructure for CKEN-based peripheral clocks and shared frequency-switch helpers for PXA2xx cores.
- Important symbols: `struct pxa_clk`, CKEN mux/rate ops (`cken_get_parent`, `cken_recalc_rate`), `clk_pxa_cken_init()`, `clkdev_pxa_register()`, `pxa2xx_core_turbo_switch()`, `pxa2xx_cpll_change()`, `pxa2xx_determine_rate()`.
- Dependencies: generic composite clock registration, PXA SMEMC MDREFR access, inline ARM coprocessor assembly for clock switching.
- Integration role: family files describe clocks/frequency tables and delegate CKEN registration and core clock transition sequences here.
- Risks: runtime clock switching uses low-level assembly and direct SDRAM refresh timing manipulation, so correctness is critical. CKEN clocks multiplex low-power/high-power fixed factors based on callback state, so stale `is_in_low_power` logic would skew rates without changing parents visibly.
- Study notes: CKEN clocks are modeled as composite mux + fixed-factor rate + gate, even though hardware may expose only a gate, because effective source/rate depends on power mode.

## `sources/bpf-next/drivers/clk/pxa/clk-pxa.h`
- Purpose: common declarations and macros for PXA clock family drivers.
- Important symbols: composite clock helper macros (`MUX_RO_RATE_RO_OPS`, `RATE_RO_OPS`, `RATE_OPS`, `MUX_OPS`), `struct desc_clk_cken`, `PXA_CKEN`/`PXA_CKEN_1RATE`, `struct pxa2xx_freq`, dummy parent setter, exported common functions.
- Dependencies: generic CCF APIs and family-specific files that provide getter/setter functions matching the macros.
- Integration role: standardizes how PXA family files define composite clock registrations and CKEN descriptors.
- Risks: macro-generated composite clocks all use `CLK_GET_RATE_NOCACHE`; misuse or mismatched helper function names would fail at compile time but can be hard to trace.
- Study notes: header documents the conceptual CKEN topology clearly: two possible parents, two fixed-factor paths, one gate.

## `sources/bpf-next/drivers/clk/pxa/clk-pxa25x.c`
- Purpose: PXA25x-specific base clocks, frequency tables, DT/non-DT init, and CKEN peripheral registrations.
- Important symbols: CCCR encoding helpers, multiplier tables `L_clk_mult`/`M_clk_mult`/`N2_clk_mult`, `pxa25x_freqs[]`, core/run/cpll/memory clock accessors, `pxa25x_clocks[]`, `pxa25x_clocks_init()`.
- Dependencies: common PXA helpers, SMEMC row count accessors, PXA CPU/clock headers, DT clock declaration.
- Integration role: builds core frequency clocks (`cpll`, `run`, `core`, `memory`), registers family-specific CKEN consumers, and provides legacy dummy clocks for non-CCF-aware users.
- Risks: DT init uses hardcoded `ioremap(0x41300000, 0x10)` rather than DT resource lookup. Frequency change support is limited to the predefined `pxa25x_freqs[]` set.
- Study notes: `pxa25x_get_clk_frequency_khz()` queries the registered clocks rather than re-deriving everything locally, so it doubles as a sanity probe of the CCF graph.

## `sources/bpf-next/drivers/clk/pxa/clk-pxa27x.c`
- Purpose: PXA27x-specific clock tree and frequency-switch logic, extending PXA25x with more power modes, system bus, LCD base, and memory-source selection.
- Important symbols: `pxa27x_freqs[]`, `pxa27x_is_ppll_disabled()`, core/run/cpll/system_bus/memory/lcd_base getters and mux ops, `pxa27x_clocks[]`, `pxa27x_clocks_init()`.
- Dependencies: common PXA helpers, SMEMC, PXA headers, DT clock declaration, fixed-rate PPLL at 312 MHz.
- Integration role: constructs the family’s base clocks and CKEN peripherals, with parent/rate behavior derived from `CCCR`, `CCSR`, and runtime `CLKCFG` bits.
- Risks: same hardcoded DT `ioremap()` issue as PXA25x. Several clocks infer mode from multiple hardware bits (`CPDIS`, turbo, fastbus), so inconsistent register state could yield surprising parent/rate combinations.
- Study notes: unlike PXA25x, some clocks expose a 13 MHz fallback parent when oscillator-forced mode is active; `lcd_base` and `memory` are read-only mux+rate composites reflecting that policy.

## `sources/bpf-next/drivers/clk/pxa/clk-pxa2xx.h`
- Purpose: shared register offsets, bit definitions, and CKEN bit numbers for PXA2xx family clock code.
- Important symbols/configuration: `CCCR`, `CCSR`, `CKEN`, `OSCC` offsets; bit masks like `CCCR_CPDIS_BIT`, `CKEN_*`, `OSCC_OON/OOK`.
- Dependencies: included by PXA25x/PXA27x drivers and common helpers.
- Integration role: centralizes low-level register layout assumptions for both families.
- Risks: overlapping symbolic values (`CKEN_ASSP`/`CKEN_USBHOST`, `CKEN_OSTIMER`/`CKEN_NSSP`, `CKEN_HWUART`/`CKEN_SSP3`, `CKEN_SSP`/`CKEN_SSP2`) rely on SoC-specific context.
- Study notes: header is purely definitional but crucial for matching CKEN descriptors and register decoding across the family.
