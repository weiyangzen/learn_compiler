# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3288.c

Source group: `group-001166-5801bc4ecb2f`
Grouped report: `Docs/researches/groups/group-001166-5801bc4ecb2f_research.md`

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
