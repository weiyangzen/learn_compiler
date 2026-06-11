# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/init.c

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/init.c`
- Purpose: initializes `iwl_fw_runtime`, forwards suspend/resume debug timepoints, and sends a few firmware-configuration commands that depend on runtime/device metadata.
- Important symbols/configuration: `iwl_fw_runtime_init()`, `iwl_fw_runtime_suspend()`, `iwl_fw_runtime_resume()`, `iwl_set_soc_latency()`, and `iwl_configure_rxq()`.
- Dependencies/integration: wires together transport, firmware image, ops hooks, sanitize callbacks, per-dump workers, and debugfs registration; uses command-version lookup to decide low-latency SOC flag behavior and uses transport DMA accessors to build `RFH_QUEUE_CONFIG_CMD`.
- Risks: `iwl_set_soc_latency()` relies on a few `BUILD_BUG_ON()` relationships between transport and firmware flag enums; `iwl_configure_rxq()` allocates a variable-sized command and only applies to family `>= 22000` with multiple RX queues.
- Study notes: this file is the runtime bootstrap glue for the rest of the subset; it does not load firmware, but it prepares the debug/dump machinery and some transport-facing command state.
