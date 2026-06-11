# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos5433.c

Source group: `group-001174-657aa675fc6d`
Grouped report: `Docs/researches/groups/group-001174-657aa675fc6d_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5433.c`
Purpose: this is the Exynos5433 SoC clock-controller description for Samsung’s Common Clock Framework integration. It models each CMU domain as data tables of PLLs, muxes, dividers, gates, fixed-rate/fixed-factor clocks, suspend register snapshots, and CPU clock policies, then registers them either at `CLK_OF_DECLARE` time or through a platform driver.

Important symbols/configuration:
- `CLKS_NR_*` constants define per-domain clock-ID table sizes from `dt-bindings/clock/exynos5433.h`; comments indicate they must track the last public clock ID plus one.
- Each domain is described by a `struct samsung_cmu_info`, populated from arrays such as `*_pll_clks`, `*_mux_clks`, `*_div_clks`, `*_gate_clks`, `*_fixed_clks`, `*_fixed_factor_clks`, `*_clk_regs`, and optional `*_suspend_regs`.
- Register blocks are split by CMU domain: `TOP`, `CPIF`, `MIF`, `PERIC`, `PERIS`, `FSYS`, `G2D`, `DISP`, `AUD`, `BUS0/1/2`, `G3D`, `GSCL`, `APOLLO`, `ATLAS`, `MSCL`, `MFC`, `HEVC`, `ISP`, `CAM0`, `CAM1`, `IMEM`.
- Parent topology is encoded with many `PNAME(...)` arrays; rate structure is heavily table-driven via `PLL_35XX_RATE`, `PLL_36XX_RATE`, `MUX`, `DIV`, `DIV_F`, `GATE`, `PLL`, `FRATE`, `FFACTOR`.
- CPU clusters use `CPU_CLK(...)` plus `exynos_cpuclk_cfg_data` tables for `APOLLO` and `ATLAS`, tying divider settings to frequency points.
- PM integration is explicit: many domains provide `*_suspend_regs`; runtime/system PM is wired through `exynos5433_cmu_pm_ops`, `exynos_arm64_cmu_suspend/resume`, and `exynos_arm64_register_cmu_pm()`.

Dependencies:
- Linux CCF/public kernel headers: `clk-provider.h`, `platform_device.h`, `pm_runtime.h`, `mod_devicetable.h`.
- Samsung clock internals from local headers: `clk.h`, `clk-cpu.h`, `clk-exynos-arm64.h`, `clk-pll.h`.
- Device tree binding IDs from `dt-bindings/clock/exynos5433.h`.
- Registration helpers/macros such as `samsung_cmu_register_one`, `CLK_OF_DECLARE`, `platform_driver_register`, and runtime PM helpers from the Exynos ARM64 clock support layer.

Integration role:
- Early/boot-critical domains (`top`, `cpif`, `mif`, `peric`, `peris`, `bus0/1/2`, `apollo`, `atlas`) are registered directly from DT via `CLK_OF_DECLARE`.
- PM-managed domains (`aud`, `cam0`, `cam1`, `disp`, `g2d`, `g3d`, `fsys`, `gscl`, `mfc`, `hevc`, `isp`, `mscl`, `imem`) are matched in `exynos5433_cmu_of_match` and registered through the `exynos5433_cmu_driver`.
- Cross-domain clock flow is central: many user clocks in one domain depend on gates exported by another domain, e.g. `FSYS` depends on `TOP`/`CPIF`, `DISP` depends on `MIF`/`TOP`, CPU domains depend on `MIF` bus PLL outputs.

Risks / review points visible in this file:
- This file is highly data-driven; correctness depends on exact register offsets, bit positions, parent names, and clock IDs. Small typos can silently break rate propagation or gating.
- There are visible suspicious entries worth auditing:
  - `mif_fixed_factor_clks` comment says outputs are half-rate, but all `FFACTOR(...)` entries use `1, 1`.
  - Several parent clock strings look malformed, e.g. `"mout_aclk-cam0_400_user"` and `"aclk-bts_decon_tv_m0"`.
  - Some gate tables appear to reuse the same register bit for multiple clocks (`aud`, `mfc`, `hevc`, `isp`, `cam1` sections show apparent collisions in the visible snippet).
  - `CLK_DIV_ATCLK_ATLASO` naming looks inconsistent with the produced clock name `"div_atclk_atlas"`.
- Suspend safety is manual and domain-specific; incorrect `*_suspend_regs` or `MUX_IGNORE_*` values could hang suspend/resume or leave required PLLs off.

Study notes:
- The main abstraction to learn is `samsung_cmu_info`: once that struct is understood, the rest of the file is repetitive domain description.
- The most instructive domains are:
  - `TOP` for the full PLL/mux/div/gate pattern.
  - `MIF` for cross-domain feeds into memory/display/CPU.
  - `APOLLO` and `ATLAS` for CPU clock switching and divider policy tables.
  - `DISP`/`FSYS` for PHY-facing fixed-rate clocks and user muxing.
- For tracing any clock, follow the chain `gate -> divider -> mux -> PLL/fixed source`, then check whether the source clock is exported from another CMU domain or registered earlier via `CLK_OF_DECLARE`.
