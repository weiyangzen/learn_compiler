# Research: sources/bpf-next/drivers/memory/samsung/exynos5422-dmc.c

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/samsung/exynos5422-dmc.c`
Purpose: devfreq-based DVFS driver for the Exynos5422 dynamic memory controller. It manages DMC clocks, regulator voltage, DRAM timing tables, and utilization feedback from counters/IRQs.

Important symbols/configuration:
- `struct exynos5_dmc` is the central runtime object: OPP table, timing arrays, DRAM timing metadata, regulators/clocks, performance counters, and governor state.
- Frequency changes go through `exynos5_dmc_target()` -> `exynos5_dmc_change_freq_and_volt()`, which performs a safe transition via a bypass clock, alternate timing bank, PLL retuning, then voltage re-alignment.
- `create_timings_aligned()` computes register values from LPDDR3 timing specs and minimum tCK constraints parsed from DT via `of_lpddr3_get_ddr_timings()` / `of_lpddr3_get_min_tck()`.
- Two utilization modes exist: polling via devfreq-event counters, or IRQ mode using DREX overflow interrupts and a coarse load heuristic. Module param `irqmode` selects IRQ mode when IRQs are present.

Dependencies/integration:
- Heavy dependencies on devfreq, OPP, regulators, common clock framework, syscon regmap, and DT DDR timing helpers from sibling headers.
- Uses `DEVFREQ_GOV_SIMPLE_ONDEMAND`; thresholds differ between IRQ and polling modes.
- Requires DT phandles for clock syscon, memory timing data, regulators, and optional devfreq-event devices.

Risks:
- Clock enable/set-parent calls in the transition path are not uniformly checked for failure; some `clk_prepare_enable()`/`clk_set_rate()` calls ignore return codes.
- Timing arrays are allocated with `TIMING_COUNT` elements, but indexed by `opp_count`; correctness depends on OPP count not exceeding that macro.
- `of_get_dram_timings()` overwrites `ret` in a loop and doesn’t break on per-OPP failure, so only the last calculation status is returned.
- IRQ-mode load estimation is deliberately approximate, not counter-accurate.

Study notes:
- The core of the driver is not governor glue but the safe memory-frequency transition sequence.
- Read timing-bank switching (`TIMINGROW0/1`, `TIMINGDATA0/1`, `TIMINGPOWER0/1`) together with bypass-clock selection to understand why two timing register sets exist.
