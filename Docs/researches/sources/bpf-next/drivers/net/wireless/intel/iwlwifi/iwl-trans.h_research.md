# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-trans.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-trans.h`
- Purpose: transport-layer contract and core shared types: RX/TX packet formats, host command structures, transport configuration/state, queue metadata, debug structures, reset scheduling helpers, and transport API declarations.
- Important symbols: `struct iwl_rx_packet`, `struct iwl_host_cmd`, `struct iwl_trans_config`, `struct iwl_trans`, `enum iwl_trans_status`, `enum iwl_trans_state`, `enum iwl_reset_mode`, inline helpers for RB sizing, reset scheduling (`iwl_trans_schedule_reset()`, `iwl_trans_fw_error()`), queue-enable wrappers, and capability checks like `iwl_trans_is_top_reset_supported()`.
- Dependencies: config/debug/firmware headers, opmode API, Linux DMA/page/skbuff APIs, and module-parameter enum `iwl_amsdu_size`.
- Integration role: canonical interface between transport implementation, opmodes, firmware command users, and queue/DMA code.
- Risks/study notes: many structures here are ABI-like between generic code and PCIe backend, not just declarations; state/status bits are heavily relied upon for correctness, so reset/error paths should be read with the inline helpers in mind, not only `.c` implementations.
