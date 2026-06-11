# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-drv.c

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-drv.c`
- Implements the core driver lifecycle: module init/exit, opmode registration table, firmware naming and async loading, old/TLV firmware parsing, firmware-section allocation, debug TLV ingestion during parse, opmode startup/shutdown, and shared module parameter definitions. Key entry points are `iwl_drv_start()`, `iwl_drv_stop()`, `iwl_opmode_register()`, `iwl_opmode_deregister()`, and the async `iwl_req_fw_callback()`.
- This is the top-level orchestrator connecting PCI/transport discovery, hardware config (`iwl-config.h`, `iwl-csr.h`), firmware ABI parsing, debug infrastructure, and opmode launch (`iwldvm`/`iwlmvm`/`iwlmld`). Risks/study points: firmware API/core compatibility logic is nontrivial; callback cleanup paths are delicate because `device_release_driver()` can free `drv`; debug TLV loading is mixed into firmware parsing; Wi-Fi 7 switches opmode based on device family/RF type; and module parameters directly affect debug domains, restart policy, power, 11n/11ax/11be behavior, and firmware selection flow.
