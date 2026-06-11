# Research: sources/bpf-next/drivers/memory/tegra/tegra124-emc.c

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra124-emc.c`
Purpose: Tegra124/Tegra132 external memory controller driver. It owns DRAM timing tables, safe clock/timing transition sequencing, OPP integration, debugfs rate control, and EMC-side ICC bandwidth enforcement.

Important symbols/configuration:
- `struct tegra_emc` holds EMC registers, MC handle, DRAM type/width/device count, current/available timings, debugfs state, ICC provider, and aggregated rate requests.
- `struct emc_timing` is the per-rate timing payload loaded from DT; it includes a large burst-register array plus mode/ZCAL/autocal fields.
- Transition sequencing is split between callback-style `tegra124_emc_prepare_timing_change()` and `tegra124_emc_complete_timing_change()`, registered through `tegra124_clk_set_emc_callbacks()`.
- `emc_request_rate()` arbitrates multiple min/max request sources, currently debugfs and ICC, and applies the result through `dev_pm_opp_set_rate()`.

Dependencies/integration:
- Strong integration with Tegra MC (`devm_tegra_memory_controller_get()`, `tegra_mc_write_emem_configuration()`), Tegra clock callbacks, DT timing tables keyed by RAM code, OPP framework, ICC, and optional debugfs.
- Probe reads DRAM type and bus width from live EMC registers, then aligns DT timing tables to the current hardware state.

Risks:
- Timing change code is hardware-sequence-sensitive; ordering mistakes would destabilize DRAM.
- Driver intentionally pins its module with `try_module_get(THIS_MODULE)` and does not implement unload complexity.
- DT timing data is mandatory for full DVFS; without a RAM-code-matching node the driver still probes, but rate flexibility may be limited to current state plus OPP behavior.
- Some sequences log timeout errors but continue unless the surrounding path checks them.

Study notes:
- This is the most sequence-heavy file in the set; read it as a state machine for DRAM-safe clock switching.
- The major conceptual split is: DT timing ingestion, transition callbacks, and policy layers (OPP/debugfs/ICC).
