## `sources/bpf-next/drivers/clk/rockchip/clk-px30.c`
Purpose: PX30 CRU/PMU clock driver. It declares PLL rate tables, CPU rate transitions, the full branch tree for core/DDR/VI/VO/VPU/peri/PMU domains, and registers both normal CRU and PMU CRU providers via `CLK_OF_DECLARE`.

Important symbols/configuration:
- `px30_pll_rates[]` and `px30_cpuclk_rates[]` encode supported PLL outputs and safe CPU-side divider settings; `px30_cpuclk_data` describes the armclk mux/divider register layout.
- `PNAME(...)` tables define parent topology for many muxes; these are the readable map of legal source relationships.
- `px30_pll_clks[]` covers `apll/dpll/cpll/npll`; `px30_pmu_pll_clks[]` covers PMU `gpll`.
- `px30_clk_branches[]` is the main CRU clock graph; `px30_clk_pmu_branches[]` is the PMU graph.
- `px30_cru_critical_clocks[]` marks clocks that must stay enabled across normal framework gating.

Dependencies:
- Linux common clock framework (`linux/clk-provider.h`) plus Rockchip helpers/macros from `"clk.h"`.
- Clock IDs from `dt-bindings/clock/px30-cru.h`.
- Device tree compatibles `"rockchip,px30-cru"` and `"rockchip,px30-pmucru"`.

Integration role:
- `px30_clk_init()` maps registers, sizes the clock table with `rockchip_clk_find_max_clk_id()`, registers PLLs, branches, armclk, soft-reset, restart notifier, and exposes the provider.
- `px30_pmu_clk_init()` does the same for the PMU-side register block.
- The file splits clocks cleanly between always-on/PMU resources and the main CRU, which matters for suspend and early boot sequencing.

Risks:
- The branch table is very large and register-bit dense; copy/paste mistakes are hard to spot and a wrong bit can silently affect unrelated hardware.
- Several clocks are tagged `CLK_IGNORE_UNUSED` or protected as critical; changing those lists can break boot, debug UART, DDR, or interconnect stability.
- Some clocks share parent names like `"dummy_cpll"` or use `CLK_SET_RATE_NO_REPARENT`; rate changes can be constrained in non-obvious ways.
- DDR and audio paths use mux+frac+gate combinations; fractional-parent interactions are a likely source of subtle rate bugs.

Study notes:
- This is a good reference for newer Rockchip clock-tree style: separate CRU/PMU providers, explicit parent-name arrays, and extensive `COMPOSITE_*` usage.
- Audio/UART/video clocks repeatedly follow the pattern `src -> frac -> mux -> gate`; understanding one instance helps with the rest.
- The CPU path is relatively compact: PLL rates, `PX30_CLKSEL0`, `px30_cpuclk_rates`, then `rockchip_clk_register_armclk()`.

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3036.c`
Purpose: RK3036 CRU clock driver. It defines the SoC PLLs, CPU clock transitions, peripheral/video/storage/audio clocks, and the single CRU provider registration path.

Important symbols/configuration:
- `rk3036_pll_rates[]` and `rk3036_cpuclk_rates[]` define available PLL/CPU operating points; CPU handling is described by `rk3036_cpuclk_data`.
- Parent maps such as `mux_busclk_p`, `mux_mmc_src_p`, `mux_i2s_pre_p`, `mux_mac_p` show a smaller, older Rockchip tree than PX30.
- `rk3036_pll_clks[]` registers `apll/dpll/gpll`, with `gpll` flagged `ROCKCHIP_PLL_SYNC_RATE`.
- `rk3036_clk_branches[]` contains both source clocks and final bus/peripheral gates.
- `rk3036_critical_clocks[]` preserves CPU/peri and DDR-related clocks.

Dependencies:
- CCF + Rockchip `"clk.h"` helper macros.
- `dt-bindings/clock/rk3036-cru.h`.
- DT compatible `"rockchip,rk3036-cru"`.

Integration role:
- `rk3036_clk_init()` performs one pre-init register write forcing `uart_pll_clk` to use GPLL, then registers PLLs, branches, armclk, soft reset, restart notifier, and the OF provider.
- This file exposes the older single-CRU model without PMU split or variant split.

Risks:
- The hardcoded `writel_relaxed(HIWORD_UPDATE(0x2, 0x3, 10), RK2928_CLKSEL_CON(13))` changes boot state before framework registration; changing/removing it can destabilize UART.
- Several bus/core divider clocks are marked read-only because CPU-rate helpers manage them; attempting to model them differently would fight the armclk code.
- Parent names like `"dummy_apll"` and multiple fractional UART/I2S/SPDIF chains mean rate propagation can be nontrivial.

Study notes:
- This file is a compact baseline for Rockchip CRU structure: PLLs, branch table, critical clocks, `CLK_OF_DECLARE`.
- Compare with `rk3128`/`rk3228` to see how the same macro vocabulary scales as SoCs add PLLs and domains.
- The timer clocks are unusual here: they mux between `xin24m` and `pclk_peri_src`, not just a fixed oscillator.

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3128.c`
Purpose: Shared RK3126/RK3128 CRU driver. It factors common PLL/CPU/branch definitions into shared init, then layers small SoC-specific branch tables on top.

Important symbols/configuration:
- `rk3128_pll_rates[]`, `rk3128_cpuclk_rates[]`, and `rk3128_cpuclk_data` define the main operating points and core register layout.
- `common_clk_branches[]` holds most of the tree, including DDR/core/peri/video/audio/UART/MMC/GMAC/power domains.
- `rk3126_clk_branches[]` and `rk3128_clk_branches[]` add the small delta between the two SoCs.
- `rk3128_common_clk_init()` centralizes CRU mapping, provider creation, PLL registration, armclk registration, soft reset, and restart registration.
- `rk3128_critical_clocks[]` is shared across both variants.

Dependencies:
- CCF + Rockchip `"clk.h"`.
- `dt-bindings/clock/rk3128-cru.h`.
- DT compatibles `"rockchip,rk3126-cru"` and `"rockchip,rk3128-cru"`.

Integration role:
- `rk3126_clk_init()` and `rk3128_clk_init()` compute SoC-specific max clock IDs, call the common init, register only their delta branches, protect critical clocks, and publish the provider.
- The split reduces duplication while keeping one driver file for both compatibles.

Risks:
- The common/variant split means register or clock-ID changes must be checked against both SoCs; a shared edit can accidentally break one variant only.
- `rk3128_common_clk_init()` sizes the provider with `max(common_nr_clks, soc_nr_clks)`; incorrect IDs in either table would create sparse/incorrect registration ranges.
- Several clocks are named similarly but sourced differently (`gpll_div2`, `gpll_div3`, `clk_24m`, multiple PLL-source muxes), so parent-selection mistakes are easy.

Study notes:
- This file is useful for seeing Rockchip’s “common branch table + variant delta” pattern.
- It also shows broader PLL fanout than RK3036, especially via `gpll_div2/gpll_div3` helper factors.
- The MMC sample/drive clocks use `RK3228_*` register macros here; that is deliberate in this snippet and worth checking in shared header definitions when tracing ABI/register layout.

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3188.c`
Purpose: Combined driver for RK3066A and RK3188/RK3188A families. It shares a large common branch table, then applies SoC-specific PLL sets, CPU divider rules, and extra branches.

Important symbols/configuration:
- `rk3188_pll_rates[]` is much broader than the RK30xx fractional tables and includes many `RK3066_PLL_RATE_NB(...)` entries; `rk3188_clk_init()` later sets `rate->nb = 1` for all defined rate-table entries on RK3188.
- Two CPU-rate models exist: `rk3066_cpuclk_rates`/`rk3066_cpuclk_data` and `rk3188_cpuclk_rates`/`rk3188_cpuclk_data`, reflecting different divider layouts.
- `common_clk_branches[]` carries the base tree; `rk3066a_clk_branches[]` and `rk3188_clk_branches[]` provide SoC-specific additions.
- `rk3066_pll_clks[]` and `rk3188_pll_clks[]` differ in PLL mode/status bit positions.
- `rk3188_critical_clocks[]` protects core/peri/interconnect clocks across both families.

Dependencies:
- CCF, Rockchip `"clk.h"`, and `dt-bindings/clock/rk3188-cru-common.h`.
- DT compatibles `"rockchip,rk3066a-cru"`, `"rockchip,rk3188a-cru"`, and `"rockchip,rk3188-cru"`.

Integration role:
- `rk3188_common_clk_init()` registers shared branches, soft reset, and restart support.
- `rk3066a_clk_init()` and `rk3188a_clk_init()` add SoC-specific PLLs/branches/armclk and then publish the provider.
- `rk3188a_clk_init()` additionally reparents `aclk_cpu_pre` to `gpll` after registration, preserving rate; `rk3188_clk_init()` first annotates all PLL rate entries with `nb = 1` and then delegates to `rk3188a_clk_init()`.

Risks:
- Post-registration clock surgery in `rk3188a_clk_init()` (`__clk_lookup`, `clk_set_parent`, `clk_set_rate`) means boot behavior depends on runtime reparenting succeeding.
- The same file supports materially different clock topologies; edits to shared branch names can affect multiple compatibles.
- `rk3188_clk_init()` mutates static rate-table entries in place before init; that is subtle shared state and easy to miss in review.

Study notes:
- This file is the clearest example here of Rockchip’s evolution path: common clock graph plus SoC-specific CPU/PLL semantics.
- Watch the distinction between RK3066A’s read-only/div-table CPU subtree and RK3188’s `aclk_cpu_pre` reparent model.
- The GRF status offsets differ (`RK3066_GRF_SOC_STATUS` vs `RK3188_GRF_SOC_STATUS`), so PLL registration is variant-sensitive even with shared macros.

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3228.c`
Purpose: RK3228 CRU driver. It models the SoC’s CPU/DDR/bus/video/peri/audio/storage/network clocks and publishes a single CRU provider.

Important symbols/configuration:
- `rk3228_pll_rates[]`, `rk3228_cpuclk_rates[]`, and `rk3228_cpuclk_data` define the CPU/PLL operating space.
- Parent lists show the SoC’s key additions: HDMI PHY as a clock source, richer DDR parents, and explicit MAC external-clock choices.
- `rk3228_pll_clks[]` registers `apll/dpll/cpll/gpll` with RK3036-style PLL ops but RK3228-specific register offsets.
- `rk3228_clk_branches[]` is the entire branch tree, including VPU/RKVDEC/VIO/GMAC/USB/audio/UART/MMC and many NOC-facing gates.
- `rk3228_critical_clocks[]` is large and interconnect-heavy, reflecting the amount of hardware that must remain clocked for system stability.

Dependencies:
- CCF + Rockchip `"clk.h"`.
- `dt-bindings/clock/rk3228-cru.h`.
- DT compatible `"rockchip,rk3228-cru"`.

Integration role:
- `rk3228_clk_init()` follows the standard Rockchip path: map registers, compute max clock ID, create provider, register PLLs and branches, protect critical clocks, register armclk/soft reset/restart notifier, publish provider.
- Compared with earlier SoCs, this file pushes more clocks behind named pre-clocks and NOC gates.

Risks:
- Many NOC and PHY-related gates are marked critical; pruning them without hardware-level validation is dangerous.
- Some “div50” branches in the snippet share register locations with their non-div50 companions; verify helper semantics and TRM expectations before changing those definitions.
- The CPU path allows multiple core parents (`apll/gpll/dpll`); parent-switch behavior matters during frequency transitions.

Study notes:
- This file is a good bridge between older RK30xx and later PX30/RK3308 layouts: still single-CRU, but with more domainized branch naming.
- HDMI PHY and USB PHY are visible as clock parents, not just consumers, which is important when tracing display or USB rate dependencies.
- The naming convention distinguishes source/pre/final clocks consistently enough to reconstruct the graph from the table alone.

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3288.c`
Purpose: RK3288/RK3288W CRU driver with suspend/resume handling. It defines the main PLL tree, CPU divider programming, large multimedia/peripheral branch graph, variant-specific `hclk_vio` wiring, and syscore save/restore around suspend.

Important symbols/configuration:
- `rk3288_pll_rates[]` is the richest rate table in this group and includes many non-basic `RK3066_PLL_RATE_NB(...)` entries.
- `rk3288_cpuclk_rates[]` and `rk3288_cpuclk_data` program both cluster-side dividers and debug/l2 divisors via `RK3288_CLKSEL0` and `RK3288_CLKSEL37`.
- `rk3288_clk_branches[]` contains the main tree; `rk3288w_hclkvio_branch[]` vs `rk3288_hclkvio_branch[]` capture the one visible variant difference in this snippet.
- `rk3288_saved_cru_reg_ids[]`, `rk3288_saved_cru_regs[]`, `rk3288_clk_suspend()`, `rk3288_clk_resume()`, and `rk3288_clk_shutdown()` implement low-level power-management preservation.
- `rk3288_critical_clocks[]` protects fabric and PMU-related clocks plus `pclk_rkpwm` for board-level regulator handoff.

Dependencies:
- CCF + Rockchip `"clk.h"`.
- `dt-bindings/clock/rk3288-cru.h`.
- DT compatibles `"rockchip,rk3288-cru"` and `"rockchip,rk3288w-cru"`.
- Uses `syscore`/`syscore_ops` directly for suspend/resume integration.

Integration role:
- `rk3288_common_init()` maps CRU once, registers PLLs and common branches, selects the variant-specific `hclk_vio` branch, registers armclk, soft reset, restart notifier, syscore hooks, and the OF provider.
- `rk3288_clk_init()` and `rk3288w_clk_init()` are thin wrappers selecting the variant enum.

Risks:
- Suspend/resume correctness depends on exact saved-register ordering and the hardcoded slow-mode write `0xf3030000` to `RK3288_MODE_CON`; mistakes here are system-fatal.
- The restart/shutdown path also forces PLL slow mode, so changes affect reboot reliability, not just runtime clocks.
- `MUXGRF` for `aclk_vcodec_pre` means part of the tree lives in GRF, not only CRU; tracing clock state requires checking both register blocks.
- Variant-specific `hclk_vio` source differs between RK3288 and RK3288W; using the wrong compatible would mis-wire display/video buses.

Study notes:
- This is the most system-level file in the set because it mixes clock-tree declaration with explicit suspend/restart policy.
- It is also a strong example of how Rockchip clock drivers expose board-facing constraints in comments, especially around deep sleep and PWM-backed regulators.
- When studying it, separate three layers: static branch graph, CPU-rate transition programming, and syscore power-management restore logic.

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3308.c`
Purpose: RK3308 CRU driver focused on audio-heavy topology. It defines PLLs, CPU transitions, bus/peri/audio/storage/network clocks, extensive I2S/SPDIF/PDM fractional trees, and the main CRU provider.

Important symbols/configuration:
- `rk3308_pll_rates[]`, `rk3308_cpuclk_rates[]`, and `rk3308_cpuclk_data` define core operating points; armclk can select from `apll/vpll0/vpll1`.
- The `PNAME(...)` set is especially large because the SoC has many audio endpoints: multiple 8-channel and 2-channel I2S blocks, SPDIF TX/RX, PDM, RTC32K sources, Wi-Fi, MAC, and mixed PLL/xin/usb parents.
- `rk3308_pll_clks[]` registers `apll/dpll/vpll0/vpll1`.
- `rk3308_clk_branches[]` is organized by diagrams and heavily uses `COMPOSITE_FRACMUX` for audio and UART clocks.
- `rk3308_critical_clocks[]` keeps bus/peri/audio backbone and DDR clocks alive.

Dependencies:
- CCF + Rockchip `"clk.h"`.
- `dt-bindings/clock/rk3308-cru.h`.
- DT compatible `"rockchip,rk3308-cru"`.

Integration role:
- `rk3308_clk_init()` follows the standard Rockchip flow: map CRU, size clock IDs, create provider, register PLLs and branches, protect critical clocks, register armclk/soft reset/restart notifier, publish provider.
- The driver exposes RK3308 as a clock-centric audio SoC: most interesting integration paths are fractional audio clocks rather than display/GPU complexity.

Risks:
- The audio tree is deep and repetitive; wrong parent names or mux bitfields can quietly break only one TX/RX direction or one channel-width variant.
- Several RX/TX “div” and “div50” definitions share very similar register patterns; review against the TRM/helper semantics before assuming they are distinct.
- Some mux parent arrays include `"dummy"` placeholders or external master-clock inputs; those are a sign that not all parent slots are functional in the same way.
- `mux_core_mask = 0x3` for armclk is wider than many earlier SoCs, so CPU parent-switch handling is more complex.

Study notes:
- This file is the clearest audio-clock case in the set; the repeated `src -> frac -> mux -> final gate/out` pattern is worth tracing once for I2S and once for SPDIF.
- RTC32K generation is also more involved than older SoCs: frac source plus divider source plus mux to the final `clk_rtc32k`.
- Compared with PX30, RK3308 shifts complexity away from display/video and toward synchronized audio-rate generation.
