## `sources/bpf-next/drivers/clk/spacemit/ccu-k1.c`
Purpose: SoC-specific clock tree description for SpacemiT K1. It instantiates PLLs, derived fixed factors, mux/div/gate clocks, groups them by hardware block (`APBS`, `MPMU`, `APBC`, `APMU`), and exposes them through `spacemit_ccu_probe()`.

Important symbols/configuration: `pll{1,2,3}_rate_tbl` hard-code legal PLL register/rate mappings; `CCU_PLL_DEFINE` and `CCU_*_DEFINE` macros materialize hundreds of `struct clk_hw` objects; `k1_ccu_{pll,mpmu,apbc,apmu}_hws` map dt-binding clock IDs to concrete clock instances; `of_k1_ccu_match` binds compatible strings to `spacemit_ccu_data`.

Dependencies: relies on `ccu_common.h`, `ccu_pll.h`, `ccu_mix.h`, `ccu_ddn.h`, Linux CCF APIs, K1 syscon register definitions from `<soc/spacemit/k1-syscon.h>`, and clock IDs from `<dt-bindings/clock/spacemit,k1-syscon.h>`.

Integration role: this file is the K1 registration table for the reusable CCU core. It does not implement clock algorithms itself; it wires register offsets, parent topology, reset-controller names, and DT compatibility to the generic CCU helpers.

Risks/study notes: correctness depends almost entirely on register bit positions and parent ordering in the large macro inventory; there are hardware quirks called out explicitly (`TWSI8` read-always-zero register, `SSPA` needing bit3 when using `i2s_bclk`); some clocks are marked critical or fixed-rate-gated, so misconfiguration can break boot, CPU, bus, or audio timing.

## `sources/bpf-next/drivers/clk/spacemit/ccu-k3.c`
Purpose: K3 counterpart to `ccu-k1.c`, defining a much larger SpacemiT K3 clock tree across `APBS`, `MPMU`, `APBC`, `APMU`, and `DCIU`.

Important symbols/configuration: `pll1`..`pll8` use PLLA-style tables via `CCU_PLLA_DEFINE`; additional derived clocks such as `pll1_dx`, `pll2_{66,33,50,25,20}`, `pll6_{80,40,20}` feed peripheral domains; `k3_ccu_*_hws` arrays map dt-binding indices to `clk_hw`; `of_k3_ccu_match` selects per-region data, including a DCIU block absent on K1.

Dependencies: uses the same generic Spacemit CCU layers as K1 plus K3 register/clock-ID headers (`k3-syscon.h`, `spacemit,k3-clocks.h`).

Integration role: SoC description layer for K3, supplying the generic CCU code with hardware topology, register addresses, reset-controller auxiliary-device names, and DT matching.

Risks/study notes: this file has many parent arrays where index order is ABI-like because mux values are raw hardware encodings; several entries deliberately reference `reserved_clk`/`external_clk`, so DT/firmware naming matters; multiple CPU clusters each have independent high-speed PLL sources, making parent ordering especially sensitive.

## `sources/bpf-next/drivers/clk/spacemit/ccu_common.c`
Purpose: shared probe/registration logic for SpacemiT CCU drivers. It registers clocks with the common clock framework and optionally spawns an auxiliary reset-controller device.

Important symbols/configuration: `spacemit_ccu_register()` allocates `clk_hw_onecell_data`, injects `regmap`/`lock_regmap` into each `ccu_common`, registers all non-NULL `clk_hw`s, and publishes an OF clock provider; `spacemit_ccu_reset_register()` builds an `auxiliary_device` named from `spacemit_ccu_data.reset_name`; `spacemit_ccu_probe()` resolves the main syscon regmap and, for PLL nodes, an extra `spacemit,mpmu` phandle used for lock polling.

Dependencies: Linux devres, OF clock provider, `regmap`, `syscon`, auxiliary bus, and the local `ccu_common.h` abstractions.

Integration role: central glue that decouples SoC files from registration mechanics. Both K1 and K3 probe paths are one-line wrappers into this file.

Risks/study notes: PLL registration assumes the `compat` argument identifies nodes needing a secondary lock regmap; NULL entries in `hws` become `ERR_PTR(-ENOENT)` intentionally; reset support is separated via auxiliary devices rather than embedded reset-controller registration.

## `sources/bpf-next/drivers/clk/spacemit/ccu_common.h`
Purpose: common data structures and helpers shared by all SpacemiT clock types.

Important symbols/configuration: `struct ccu_common` stores base regmaps plus either DDN/MIX registers (`reg_ctrl`, `reg_fc`, `mask_fc`) or PLL registers (`reg_swcr1..3`); `struct spacemit_ccu_data` packages reset-controller name and the onecell clock table; `ccu_read()` and `ccu_update()` centralize regmap access using symbolic register field names.

Dependencies: Linux `clk-provider`, `platform_device`, `regmap`.

Integration role: foundational header that lets PLL, mux/div/gate, and DDN implementations share a uniform `clk_hw` embedding and register-access conventions.

Risks/study notes: the union in `ccu_common` saves space but means each clock type must only use the register members relevant to its macro family; `ccu_read()` ignores the `regmap_read()` return value, so callers assume register access succeeds.

## `sources/bpf-next/drivers/clk/spacemit/ccu_ddn.c`
Purpose: implements SpacemiT DDN clocks, described as M/N dividers with an implicit factor of 2.

Important symbols/configuration: `ccu_ddn_calc_rate()` computes `prate * den / pre_div / num`; `ccu_ddn_calc_best_rate()` uses `rational_best_approximation()` constrained by numerator/denominator bitfields; `spacemit_ccu_ddn_ops` exposes `recalc_rate`, `determine_rate`, and `set_rate`.

Dependencies: Linux CCF and `linux/rational.h`; register field layout comes from `struct ccu_ddn` populated by macros in `ccu_ddn.h`.

Integration role: reusable algorithm backend for clocks like slow UART and I2S system clocks instantiated in the K1/K3 SoC files.

Risks/study notes: no explicit divide-by-zero guard exists in `recalc_rate()` if hardware contains zero numerator; `set_rate()` writes the approximation directly with no frequency-change handshake, so this clock type assumes plain register programming is sufficient.

## `sources/bpf-next/drivers/clk/spacemit/ccu_ddn.h`
Purpose: type definitions and macros for declaring DDN clocks.

Important symbols/configuration: `struct ccu_ddn` extends `ccu_common` with numerator/denominator masks/shifts and `pre_div`; `CCU_DDN_DEFINE` generates a static clock instance with computed bitmasks; `CCU_DDN_INIT` binds it to `spacemit_ccu_ddn_ops`.

Dependencies: Linux bitops/CCF and `ccu_common.h`.

Integration role: declaration-side metaprogramming layer used heavily by K1/K3 to create DDN clocks without handwritten structs.

Risks/study notes: macro users must provide correct shift/width pairs because masks are derived mechanically; `pre_div` is a raw integer field, so a bad value silently skews rates.

## `sources/bpf-next/drivers/clk/spacemit/ccu_mix.c`
Purpose: generic implementation for SpacemiT “mix” clocks that combine gate, fixed factor, divider, mux, and optional frequency-change trigger behavior.

Important symbols/configuration: `ccu_gate_{enable,disable,is_enabled}` implement normal/inverted gate semantics; `ccu_mix_trigger_fc()` sets `mask_fc` and polls until hardware clears it; `ccu_mix_calc_best_rate()` brute-force searches all parents and divider values; the exported `spacemit_ccu_*_ops` tables cover gate-only, factor-only, mux-only, div-only, and mixed compositions.

Dependencies: Linux CCF plus `ccu_mix.h`/`ccu_common.h`.

Integration role: algorithm engine behind most non-PLL clocks in K1/K3, including muxes, dividers, combined mux-div-gates, and split FC-register variants.

Risks/study notes: `ccu_mix_calc_best_rate()` initializes `best_rate` to 0 and compares with `abs(best_rate - rate)`, which works pragmatically but makes “closest to zero” the implicit first baseline; search is exhaustive but only over integer divisors `1..2^width`; FC polling is only triggered when `reg_fc` is nonzero, so declarations must opt in correctly.

## `sources/bpf-next/drivers/clk/spacemit/ccu_mix.h`
Purpose: declarative header for mix-style clocks and their configuration fragments.

Important symbols/configuration: configuration structs model gate mask/inversion, fixed factor, mux shift/width, and divider shift/width; macros such as `CCU_GATE_DEFINE`, `CCU_MUX_GATE_DEFINE`, `CCU_MUX_DIV_GATE_FC_DEFINE`, and `CCU_MUX_DIV_GATE_SPLIT_FC_DEFINE` emit fully initialized static `struct ccu_mix` objects; `CCU_PARENT_HW` and `CCU_PARENT_NAME` bridge hardware and firmware parent references.

Dependencies: Linux CCF and `ccu_common.h`.

Integration role: primary authoring surface for SoC clock-tree files. Nearly every non-PLL clock in `ccu-k1.c` and `ccu-k3.c` is created through this macro set.

Risks/study notes: macro parameter ordering is dense and easy to misuse, especially the divider-vs-mux shift arguments and split FC register forms; parent arrays are embedded in static init data, so parent order defines hardware mux values.

## `sources/bpf-next/drivers/clk/spacemit/ccu_pll.c`
Purpose: implementation of SpacemiT PLL and PLLA clock operations, including enable/disable, rate selection from tables, initialization, and lock polling.

Important symbols/configuration: `ccu_pll_lookup_best_rate()` chooses the nearest table entry by absolute delta; regular PLLs use enable bit `BIT(31)` in `SWCR3`, while PLLA uses `BIT(16)` in `SWCR2`; `ccu_pll_init()`/`ccu_plla_init()` detect whether current register contents match a known table and otherwise disable and seed the first table entry; `spacemit_ccu_{pll,plla}_ops` export the two variants.

Dependencies: Linux CCF, math helpers, `regmap`, and table/config types from `ccu_pll.h`.

Integration role: core runtime for K1/K3 root PLLs. The SoC files contribute only rate tables and register offsets; this file handles actual policy and hardware sequencing.

Risks/study notes: rate changes are table-only, not formula-derived; if hardware boots with unknown PLL register contents, init rewrites them to entry 0; `recalc_rate()` warns and returns 0 on unmatched hardware state; enable paths rely on `lock_regmap` having been set correctly by probe.

## `sources/bpf-next/drivers/clk/spacemit/ccu_pll.h`
Purpose: PLL data structures and declaration macros for both regular PLL and PLLA variants.

Important symbols/configuration: `struct ccu_pll_rate_tbl` captures the register image for one supported rate; comments document the ABI difference between regular PLL and PLLA register layouts; `CCU_PLL_RATE` and `CCU_PLLA_RATE` build entries; `CCU_PLL_DEFINE`/`CCU_PLLA_DEFINE` wrap `CCU_PLL_X_DEFINE` and bind instances to the correct ops table.

Dependencies: Linux CCF and `ccu_common.h`.

Integration role: table-driven declarative interface used by K1/K3 root-clock definitions.

Risks/study notes: only enumerated table entries are valid operating points; the parent for every PLL is defined as `clk_parent_data { .index = 0 }`, so parent resolution is implicit and handled externally by the framework/DT.

## `sources/bpf-next/drivers/clk/spear/Makefile`
Purpose: build list for SPEAr clock sources.

Important symbols/configuration: always builds the generic helper files (`clk.o`, `clk-aux-synth.o`, `clk-frac-synth.o`, `clk-gpt-synth.o`, `clk-vco-pll.o`); conditionally adds SoC clock trees based on `CONFIG_ARCH_SPEAR3XX`, `CONFIG_ARCH_SPEAR6XX`, `CONFIG_MACH_SPEAR1310`, and `CONFIG_MACH_SPEAR1340`.

Dependencies: Kbuild configuration symbols.

Integration role: separates reusable synthesizer/PLL implementations from SoC-specific topologies.

Risks/study notes: only listed SoC files participate in the build; missing config selection would omit the corresponding machine clock tree entirely.

## `sources/bpf-next/drivers/clk/spear/clk-aux-synth.c`
Purpose: implements SPEAr “auxiliary synthesizer” clocks, which derive output rates from `(Fin * X / Y)` with optional extra division by 2 depending on equation select.

Important symbols/configuration: `default_aux_masks` describes register layout; `aux_calc_rate()` interprets rate tables; `clk_aux_recalc_rate()` decodes equation/X/Y from hardware; `clk_register_aux()` registers both the synth clock and an optional gate clock on the same register.

Dependencies: Linux CCF, MMIO accessors, heap allocation, and `clk.h` for rate-table/mask definitions.

Integration role: reusable synthesizer used by SPEAr SoC files for UART, GMAC PHY, I2S, ADC, and similar clocks.

Risks/study notes: rate calculations scale by `10000` to limit overflow and accept up to ~10 KHz error; error handling is mixed because some register failures return `NULL` instead of `ERR_PTR`; optional gate registration shares the same register and spinlock as the synth.

## `sources/bpf-next/drivers/clk/spear/clk-frac-synth.c`
Purpose: fractional synthesizer implementation for SPEAr clocks using a 17-bit divider field.

Important symbols/configuration: `DIV_FACTOR_MASK` isolates the register field; `frac_calc_rate()` and `clk_frac_recalc_rate()` implement `Fout = Fin / (2 * div)` with fixed-point scaling; `clk_register_frac()` creates a single-parent adjustable clock from a rate table.

Dependencies: Linux CCF/MMIO and SPEAr `clk.h`.

Integration role: used where SoC files need fractional output clocks such as CLCD pixels, general synthesizers, or system synthesis.

Risks/study notes: zero divider returns 0 rather than error; rate fidelity is intentionally approximate because of scaling; registration returns `NULL` on some failures rather than preserving the original error pointer.

## `sources/bpf-next/drivers/clk/spear/clk-gpt-synth.c`
Purpose: synthesizer for general-purpose timer clocks with rate formula `Fin / ((2^(N+1)) * (M+1))`.

Important symbols/configuration: `GPT_MSCALE_MASK` and `GPT_NSCALE_*` decode the divider register; `gpt_calc_rate()` uses rate-table entries; `clk_gpt_recalc_rate()` reconstructs the composite divisor; `clk_register_gpt()` performs standard single-parent clock registration.

Dependencies: Linux CCF/MMIO and SPEAr `clk.h`.

Integration role: reusable helper for GPT-related programmable clocks in SPEAr platforms.

Risks/study notes: implementation assumes register encoding exactly matches the documented split M/N layout; failures again collapse to `NULL` after logging; arithmetic is straightforward integer division, so rounding is toward zero.

## `sources/bpf-next/drivers/clk/spear/clk-vco-pll.c`
Purpose: combined VCO/PLL implementation for SPEAr, where VCO programs mode/M/N and PLL programs post-divider `P`, with shared enable/lock hardware.

Important symbols/configuration: `pll_calc_rate()` is the core formula engine for both VCO and PLL views; `clk_register_vco_pll()` registers up to three related clocks: optional gate, VCO clock, and PLL clock; `clk_pll_ops` forces `CLK_SET_RATE_PARENT`; register bit definitions cover normal and dithered modes plus lock/enable fields.

Dependencies: Linux CCF/MMIO and SPEAr `clk.h`.

Integration role: main programmable root-clock primitive for `spear1310_clock.c` and `spear1340_clock.c`, which instantiate multiple VCO/PLL pairs from it.

Risks/study notes: VCO and PLL are tightly coupled, so parent/rate behavior depends on both objects being registered consistently; `clk_pll_round_rate_index()` assumes ordered rate tables; some error paths return `ERR_PTR(-ENOMEM)` even when the underlying failure cause is different.

## `sources/bpf-next/drivers/clk/spear/clk.c`
Purpose: tiny helper for table-based rate rounding across SPEAr clock helpers.

Important symbols/configuration: `clk_round_rate_index()` iterates an ordered rate table via callback `calc_rate`, keeping the last rate not exceeding the requested threshold.

Dependencies: Linux CCF types and the callback typedef from `clk.h`.

Integration role: shared utility called by aux, frac, GPT, and VCO/PLL code to convert desired rates into table indices.

Risks/study notes: table order matters; the algorithm expects monotonically increasing rates and otherwise returns surprising choices.

## `sources/bpf-next/drivers/clk/spear/clk.h`
Purpose: common SPEAr clock-framework declarations for custom clock types and register helpers.

Important symbols/configuration: defines mask constants for auxiliary synths; declares rate-table structs (`aux_rate_tbl`, `frac_rate_tbl`, `gpt_rate_tbl`, `pll_rate_tbl`), per-clock instance structs (`clk_aux`, `clk_frac`, `clk_gpt`, `clk_vco`, `clk_pll`), and registration APIs; `clk_calc_rate` and `clk_round_rate_index()` support ordered-table selection.

Dependencies: Linux CCF, spinlock types, basic integer types.

Integration role: shared ABI between generic SPEAr clock helper implementations and SoC-specific clock-tree builders.

Risks/study notes: several structs expose raw MMIO pointers and mutable rate-table pointers, so the framework assumes the SoC files supply long-lived static data.

## `sources/bpf-next/drivers/clk/spear/spear1310_clock.c`
Purpose: full SPEAr1310 machine clock topology builder. It defines register offsets/bitfields, rate tables, parent-name arrays, and a large `spear1310_clk_init()` routine that registers every fixed-rate, mux, synth, gate, and derived clock.

Important symbols/configuration: dense macro block names SoC register layout; tables such as `pll_rtbl`, `pll4_rtbl`, `aux_rtbl`, `clcd_rtbl`, `adc_rtbl`, and `gen_rtbl` encode supported operating points; parent arrays document mux choices for CPU, UART, GMAC, CLCD, I2S, RAS peripherals, etc.; `_lock` serializes MMIO access.

Dependencies: Linux clkdev/CCF helpers, SPEAr custom synth helpers from `clk.h`, and the device-name conventions used in `clk_register_clkdev()`.

Integration role: board/machine-specific constructor binding abstract clock helpers to SPEAr1310 hardware blocks and consumer device names.

Risks/study notes: device lookup strings are part of the integration contract; many rates are comments-only justifications for hard-coded divider tables; the file mixes root clocks, peripheral clocks, and RAS-area clocks in one init path, so ordering matters for parent availability.

## `sources/bpf-next/drivers/clk/spear/spear1340_clock.c`
Purpose: SPEAr1340 clock-tree construction, similar in style to SPEAr1310 but with a different system-clock architecture and a broader peripheral set.

Important symbols/configuration: adds `SYS_CLK_CTRL` and system/AMBA synth tables (`sys_synth_rtbl`, `amba_synth_rtbl`) to drive CPU/AHB selection; maintains extensive PLL, aux, frac, CLCD, I2S, ADC, and generic synth tables; `spear1340_clk_init()` registers clocks for UART0/1, GMAC, CLCD, I2S, SPDIF, Mali, video blocks, cameras, PWM, and more.

Dependencies: same CCF/clkdev/custom SPEAr helper stack as `spear1310_clock.c`.

Integration role: SoC-specific registration layer for SPEAr1340, wiring fixed names and register encodings to generic helper implementations.

Risks/study notes: system-clock selection is more complex than 1310 because `sys_mclk`, `cpu_clk`, `cpu_div3_clk`, `ahb_clk`, and `apb_clk` chain through multiple programmable synths and muxes; as with 1310, correctness depends on ordered rate tables and exact consumer-name strings passed to `clk_register_clkdev()`.
