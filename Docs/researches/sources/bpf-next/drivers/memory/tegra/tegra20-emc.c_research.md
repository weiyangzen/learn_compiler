# Research: sources/bpf-next/drivers/memory/tegra/tegra20-emc.c

Source group: `group-002276-63dc7a39f964`
Grouped report: `Docs/researches/groups/group-002276-63dc7a39f964_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra20-emc.c`
Purpose: Full Tegra20 External Memory Controller driver. It manages timing tables from DT, clock-change handshakes, devfreq-based scaling, debugfs controls, IRQ handling, DRAM identification, and ICC-based bandwidth requests.

Important symbols/configuration:
- Register definitions for EMC timing, debug, power-stat, MRR, calibration, and clock-change control.
- `struct emc_timing`: one EMC frequency point with a flat register image for `emc_timing_registers[]`.
- `struct tegra_emc`: main state object, including timings, rate requests from multiple subsystems, debugfs, devfreq, ICC provider, LPDDR2 identity fields, and lock.
- Timing management:
  - `tegra20_emc_load_timings_from_dt()`, `load_one_timing_from_dt()`
  - `tegra20_emc_find_timing()`
  - `emc_prepare_timing_change()` / `emc_complete_timing_change()`
  - `tegra20_emc_clk_change_notify()` clock notifier.
- Rate arbitration:
  - `requested_rate[EMC_RATE_*]` tracks devfreq/debugfs/ICC constraints.
  - `emc_request_rate()` resolves a global min/max envelope and applies it through OPP.
- Runtime control:
  - debugfs `available_rates`, `min_rate`, `max_rate`
  - devfreq simple-ondemand integration
  - ICC provider: `emc_icc_set()` converts BW to minimum EMC clock based on DRAM bus width.
- DRAM discovery:
  - LPDDR2 mode register reads (`emc_read_lpddr_mode_register()`)
  - RAM-code and optional LPDDR2-info matching in DT (`tegra20_emc_find_node_by_ram_code()`).

Dependencies:
- Clock, OPP, devfreq, debugfs, IRQ, ICC, DT APIs.
- `soc/tegra/common.h`, `soc/tegra/fuse.h`, `jedec_ddr.h`, `of_memory.h`.
- Requires DT-provided timing tables compatible with `"nvidia,tegra20-emc-table"`.

Integration role:
- Directly controls EMC hardware on Tegra20, unlike later BPMP-backed designs.
- Serves as both a clock/DVFS consumer and an ICC provider to translate bandwidth requests into clock rates.

Risks:
- Probe ignores failures from `tegra20_emc_interconnect_init()` and `tegra20_emc_devfreq_init()` because their return values are not checked; the driver can succeed with partial functionality.
- Timing correctness depends entirely on DT table contents and exact register ordering in `emc_timing_registers[]`.
- The MRR-based LPDDR2 identification path can disable timing selection if reads fail (`mrr_error`), falling back to no timing table.

Study notes:
- This is the clearest “software owns EMC DVFS” implementation in the subset.
- The multi-source rate constraint model (`DEVFREQ`, `DEBUG`, `ICC`) is a useful pattern reused conceptually in later drivers, though later SoCs offload the actual decision.
