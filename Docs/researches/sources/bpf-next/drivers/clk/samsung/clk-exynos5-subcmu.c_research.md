# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos5-subcmu.c

Source group: `group-001173-67bc924955f3`
Grouped report: `Docs/researches/groups/group-001173-67bc924955f3_research.md`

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
