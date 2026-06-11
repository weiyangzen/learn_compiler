# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos-clkout.c

Source group: `group-001171-1d66f7c1f4eb`
Grouped report: `Docs/researches/groups/group-001171-1d66f7c1f4eb_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos-clkout.c`
- Purpose: driver for the Exynos external clock-output pin, implemented as a single composite clock combining a mux and a gate over the PMU debug register.
- Important symbols: `EXYNOS_PMU_DEBUG_REG`, disable bit at shift 0, mux field at shift 8, and per-generation mux masks from `struct exynos_clkout_variant` (`EXYNOS4_CLKOUT_MUX_MASK` vs `EXYNOS5_CLKOUT_MUX_MASK`).
- Probe flow: because the child may have no dedicated DT node, `exynos_clkout_match_parent_dev()` matches the parent PMU compatible to select the mux mask. Probe then resolves up to 32 `clkoutN` input clocks from DT, maps the PMU block, wires `clk_gate` and `clk_mux` structures to the same register, registers a composite `clkout` clock, and exposes it via `of_clk_add_hw_provider()`.
- PM/integration role: suspend/resume save and restore the single PMU debug register value. This driver is independent of the Samsung CMU table framework and is designed to be instantiated as an MFD child of the PMU device.
- Risks: missing parent clocks are silently represented by `"none"` placeholders, and `parent_count` is set to the highest successfully seen index plus one, so sparse DT parent definitions can leave invalid selectable slots in the mux namespace. The code also only `clk_put()`s parent references on probe failure, not on normal remove.
- Study notes: this is a compact example of `clk_hw_register_composite()` usage. The key design choice is deriving behavior from the parent PMU compatible instead of its own `of_match_table`, because the child may not own a node.
