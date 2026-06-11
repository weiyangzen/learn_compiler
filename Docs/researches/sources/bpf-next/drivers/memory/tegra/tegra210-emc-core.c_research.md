# Research: sources/bpf-next/drivers/memory/tegra/tegra210-emc-core.c

Source group: `group-002276-63dc7a39f964`
Grouped report: `Docs/researches/groups/group-002276-63dc7a39f964_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra210-emc-core.c`
Purpose: Core Tegra210 EMC driver. It loads reserved-memory timing tables, picks a revision-specific sequence, attaches to the Tegra EMC clock provider, manages refresh derating/training, exposes debugfs, and handles suspend/resume.

Important symbols/configuration:
- `tegra210_emc_sequences[]`: currently only `tegra210_emc_r21021`.
- `tegra210_emc_table_register_offsets`: massive register-index map describing how timing-table arrays map to real EMC/MC registers, including burst, trim, per-channel, MC, and LA-scale regions.
- Periodic operations:
  - `tegra210_emc_train()` / start/stop timer
  - `tegra210_emc_poll_refresh()` / start/stop timer
  - thermal cooling-device ops toggle refresh polling.
- Core helpers:
  - `tegra210_emc_set_refresh()`
  - `tegra210_emc_mrr_read()`
  - `tegra210_emc_do_clock_change()`
  - `tegra210_emc_find_timing()`
  - `tegra210_emc_wait_for_update()`
  - DLL helpers, compensation helpers, power-ramp helpers, timing adjustment.
- Clock provider integration:
  - `tegra210_emc_set_rate()` is the callback used by `tegra210_clk_emc_attach()`.
  - `provider.configs[]` is populated from the timing table and `MC_EMEM_ARB_MISC0_EMC_SAME_FREQ`.
- Debugfs files: `available_rates`, `min_rate`, `max_rate`, `temperature`.
- Probe flow:
  - map EMC + channel windows
  - detect DRAM type/device/channel count
  - attach reserved-memory `nominal` and optional `derated` tables
  - validate timings, select current rate, choose sequence by table revision
  - attach to EMC clock and register thermal cooling device.

Dependencies:
- Tegra clock framework (`tegra210_clk_emc_attach/detach/update_setting`, EMC DLL controls).
- Reserved memory loader populated by `tegra210-emc-table.c`.
- Thermal framework, debugfs, DT, MC accessors.
- `tegra210-emc.h` / `tegra210-mc.h`.

Integration role:
- Central orchestrator for Tegra210 EMC. The sequence file supplies hardware steps; this core file supplies table management, runtime policy, timers, and external interfaces.

Risks:
- Probe requires the live EMC clock rate to match an entry in the reserved-memory table exactly.
- `tegra210_emc_validate_timings()` only performs monotonicity/basic checks; malformed tables could still pass.
- Refresh polling and training both act on live DRAM state via timers; race control relies on `emc->lock`.
- Remove path detaches the clock and releases reserved memory, but the module otherwise assumes this subsystem remains resident and stable.

Study notes:
- The key abstraction is “reserved-memory timing tables + revision-specific sequence”.
- The register-offset table is ABI-like: table layout in memory must stay in lockstep with these indexes.
