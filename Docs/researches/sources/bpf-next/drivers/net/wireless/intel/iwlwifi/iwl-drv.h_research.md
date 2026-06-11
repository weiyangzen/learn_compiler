# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-drv.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-drv.h`
- Declares the bus-agnostic driver API (`iwl_drv_start/stop`), firmware-name helper, Wi-Fi 7 capability helper, radio-config bit macros for NVM parsing, export-symbol policy macros, and KUnit visibility helpers. The doc block summarizes the intended init flow across bus layer, driver, firmware load, and opmode startup.
- Integration role is small but foundational: transport code calls into this API, and modular builds depend on `IWL_EXPORT_SYMBOL`. Risks/study points: symbol export behavior changes with `CONFIG_IWLWIFI_OPMODE_MODULAR`, and the header’s flow documentation is useful context for reading `iwl-drv.c` because many callbacks and async transitions otherwise look indirect.
