# Research: sources/bpf-next/drivers/clk/stm32/clk-stm32mp1.c

Source group: `group-001185-63425b557d1d`
Grouped report: `Docs/researches/groups/group-001185-63425b557d1d_research.md`

## `sources/bpf-next/drivers/clk/stm32/clk-stm32mp1.c`
- Purpose: older STM32MP1-specific RCC clock driver with its own clock framework, predating the generic `clk-stm32-core.*` layer.
- Important symbols/configuration:
  - Large register-offset block defines RCC layout for MP1.
  - Parent arrays (`*_src`, `ref*`, `cpu_src`, etc.) encode mux topologies visible to the clock framework.
  - Local `struct clock_config`, `gate_cfg`, `mux_cfg`, `div_cfg`, and composite wrappers are MP1-specific and separate from the generic header.
  - Specialized behavior:
    - `mp1_gate_clk_ops` handles set/clear-style gates.
    - `mp1_mgate_clk_ops` shares one hardware gate among multiple logical clocks via `stm32_mgate.flag`.
    - `clk_mmux_ops` keeps multiple logical clocks reparented together when they share one mux.
    - `pll_ops` implement MP1 PLL enable/status/rate logic, including fractional mode.
    - `timer_ker_ops` derives timer kernel rates from APB prescaler and `TIMPRE`.
    - `rtc_div_clk_ops` only applies divider logic when RTC parent is `ck_hse`.
  - `stm32mp1_clock_cfg[]` is the main topology table, created through many macros.
  - `stm32mp1_clock_secured[]` plus `stm32_check_security()` skip secure-only clocks on the non-secure compatible.
- Dependencies: Linux common clock framework, DT bindings `stm32mp1-clks.h`, reset support, platform driver plumbing.
- Integration role: standalone platform driver `stm32mp1_rcc`; it maps RCC MMIO, registers reset controller, registers clocks, and exposes providers. Unlike later SoCs, it does not use `clk-stm32-core.c`.
- Risks:
  - Multiple custom mini-frameworks (`mgate`, `mmux`, local composite code) make MP1 behavior diverge from newer STM32 drivers.
  - `stm32mp1_rcc_clocks_remove()` removes providers from child nodes, while init registers provider on `dev_of_node(dev)`; cleanup asymmetry is notable.
  - PLL enable busy-waits with hardcoded timeout/`udelay`; failures surface only as nonzero return from enable.
  - Security filtering is table-driven and static; any mismatch with hardware security policy would silently hide or expose clocks incorrectly.
- Study notes: this file is useful as the “legacy implementation” baseline. Compare it with `clk-stm32-core.c` to see how MP13/MP21/MP25 later generalized shared concepts like mux sync and gate handling.
