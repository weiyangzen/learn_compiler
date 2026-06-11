# Research: sources/bpf-next/drivers/memory/tegra/tegra30-emc.c

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra30-emc.c`
- Purpose: full Tegra30 external memory controller driver, handling DT timing-table ingestion, clock-rate transitions, EMC/MC synchronization, interrupt handling, debugfs controls, and ICC provider registration.
- Important symbols: `emc_timing_registers[]` defines the serialized DT timing register order; `struct emc_timing` holds one EMC frequency point; `struct tegra_emc` is the runtime state; `emc_prepare_timing_change()` and `emc_complete_timing_change()` implement the clock-change handshake; `emc_round_rate()` constrains rate selection to valid timings; debugfs files `available_rates`, `min_rate`, `max_rate` expose user control.
- Dependencies: Tegra MC core, Tegra clock APIs, OPP framework, Linux interconnect provider APIs, DT timing properties, JEDEC LPDDR helpers, and a platform IRQ.
- Integration role: this driver is the active EMC policy engine for Tegra30. It consumes MC timing info, coordinates MC arbiter setup through `tegra_mc_write_emem_configuration()`, exposes an ICC provider for DRAM bandwidth consumers, and uses clock notifiers to bracket clock changes.
- Risks: timing changes intentionally manipulate refresh, self-refresh, DLL state, pad VREF, and MC outstanding-request limits, so failure mid-sequence can leave `bad_state` set and the hardware unsafe; DT timing ordering must exactly match `emc_timing_registers[]`; `try_module_get(THIS_MODULE)` intentionally prevents unload, signaling teardown complexity.
- Study notes: the PRE/POST rate-change notifier flow is the core algorithm here; read `emc_prepare_timing_change()` in order, since it mirrors the hardware transition protocol step by step.
