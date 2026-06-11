# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra210.c

Source group: `group-001192-b3b382e4df10`
Grouped report: `Docs/researches/groups/group-001192-b3b382e4df10_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra210.c`
- Purpose: Main Tegra210 CAR driver. It defines PLL behavior, special hardware sequences, peripheral clocks, EMC/MC clocks, reset hooks, suspend/resume handling, and MBIST workarounds.
- Important symbols/config:
  - Extensive MMIO register definitions for PLLs, UTMIP/XUSB/SATA sequences, EMC DLL, MBIST override registers, and CPU/reset state.
  - Many `tegra_clk_pll_params` plus frequency tables for `pll_x/c/c2/c3/c4/m/mb/e/re/p/a/a1/d/d2/dp/u`; several include `set_defaults`, SDM/SSC support, dynamic ramp, or VCO-out semantics.
  - `tegra210_pg_mbist_war[]` describes per-powergate workaround handlers and dependent clocks.
  - `init_table[]`, `devclks[]`, `tegra210_clks[]`, `tegra210_audio_plls[]` drive registration and boot-time setup.
- Dependencies:
  - Generic Tegra clock helpers, CCF, reset framework, syscore PM, PMC APIs, DT bindings for clocks/resets, and local Tegra210 EMC clock implementation.
  - Direct ioremaps of CAR plus APE/DISPA/VIC MMIO for MBIST workarounds.
- Integration role:
  - `tegra210_clock_init()` is the single early init path: map resources, derive oscillator / `pll_ref`, register fixed clocks, PLLs, periphs, audio clocks, special resets, DT provider, clkdev aliases, MBIST clock caches, CPU CAR ops, and syscore callbacks.
  - `tegra210_periph_clk_init()` registers Tegra210-specific derived/periph clocks including SOR, DPAUX, LA, SDMMC2/4, `emc`, and `mc`.
  - Exports helper APIs for PLLE/XUSB/SATA hardware sequencing, EMC DLL programming, MBIST handling, and UTMIPLL IDDQ control for other Tegra subsystems.
- Risks:
  - Many boot-state assumptions: default-check helpers only warn, but later code depends on firmware not leaving PLLs in hostile states.
  - MBIST WAR code touches unrelated IP blocks directly and depends on clock bulk-preparation plus exact magic bits; failures are hard to reason about.
  - Several paths are timing-sensitive (`udelay`, `fence_udelay`, lock polling) and operate before full kernel subsystems are available.
  - Early ioremap failures return without unwinding prior mappings; acceptable for init-only code but worth noting.
  - Special reset IDs are offset past peripheral reset banks; callers must use Tegra210-specific numbering correctly.
- Study notes:
  - Good reference for Tegra’s advanced PLL programming model: fixed-MDIV calculation, fractional SDM handling, dynamic ramp (`PLLX`), and VCO/post-divider exposure.
  - `tegra210_init_pllu()` is unusual: it may enable PLLU manually, then switch it into hardware-controlled sequencing mode.
  - SOR clock comments explain a semantic compatibility shim with newer BPMP-managed SoCs.
  - `tegra210_clock_apply_init_table()` is deferred via global hook in `clk.c`, not applied directly in `tegra210_clock_init()`.
