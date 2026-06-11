# Research: sources/bpf-next/drivers/clk/samsung/clk-acpm.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-acpm.c`
Purpose: Samsung ACPM-backed clock provider that delegates rate control to firmware via the Exynos ACPM protocol.

- Important symbols: `struct acpm_clk` wraps `clk_hw` plus ACPM handle and clock ID; `gs101_acpm_clks[]` names the exported clocks; `acpm_clk_ops` forwards `recalc_rate` and `set_rate` into `handle->ops.dvfs_ops`; `acpm_clk_probe()` allocates a onecell provider and registers each ACPM clock.
- Dependencies: common clock framework, Samsung ACPM protocol API (`linux/firmware/samsung/exynos-acpm-protocol.h`), platform driver core, and OF clock-provider registration.
- Integration role: exposes firmware-controlled DVFS clocks as Linux `clk_hw` objects, apparently for GS101-class Samsung systems.
- Risks: despite defining `struct acpm_clk_driver_data`, probe hardcodes `acpm_clk_gs101` instead of using match data, so the design is only partially generalized. The code assumes ACPM clock IDs are dense, zero-based, and gapless. `determine_rate()` does not modify `req`, so callers effectively optimistically request a rate and learn the actual value only after `recalc_rate()`.
- Study notes: there is no OF match table in the visible file; binding seems to rely on a platform device ID (`"gs101-acpm-clk"`) and a parent device node for ACPM handle lookup.
