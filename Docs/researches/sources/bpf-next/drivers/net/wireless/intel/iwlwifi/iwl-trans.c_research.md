# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-trans.c

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-trans.c`
- Purpose: common transport implementation above PCIe-specific backends: allocation, firmware lifecycle, host-command dispatch, TX/RX queue control, memory access, reset escalation, reprobe scheduling, and error/restart coordination with opmode.
- Important symbols: restart tracking structs/workers, `iwl_trans_send_cmd()`, `iwl_trans_start_hw/fw()`, `iwl_trans_stop_device()`, `iwl_trans_tx()/reclaim()`, TXQ alloc/enable/disable/wait helpers, NIC access wrappers, PNVM/reduce-power loaders, `iwl_trans_determine_restart_mode()`.
- Dependencies: opmode callbacks, module params (`fw_restart`), FH constants, PCIe transport backends (`iwl_trans_pcie_*`, gen1/gen2 helpers), firmware-image lookup, Linux workqueues and device reprobe.
- Integration role: central orchestrator for all non-opmode device control; it shields upper layers from PCIe transport details while still enforcing device-state rules.
- Risks/study notes: restart escalation is stateful per device name and time-based; many APIs hard-fail unless `state == IWL_TRANS_FW_ALIVE`; reset worker and stop path share a careful handshake via `STATUS_RESET_PENDING` and `restart.mode.context`, which is key for avoiding double dumps/resets.
