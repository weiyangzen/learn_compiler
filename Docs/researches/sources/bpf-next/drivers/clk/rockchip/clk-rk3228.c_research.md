# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3228.c

Source group: `group-001166-5801bc4ecb2f`
Grouped report: `Docs/researches/groups/group-001166-5801bc4ecb2f_research.md`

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
