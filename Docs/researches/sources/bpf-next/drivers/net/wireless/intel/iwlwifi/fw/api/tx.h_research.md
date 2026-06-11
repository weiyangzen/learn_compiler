# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/tx.h

Source group: `group-002806-3177545d8fc6`
Grouped report: `Docs/researches/groups/group-002806-3177545d8fc6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/tx.h`
- Purpose: primary TX ABI for frame submission, offload/security hints, TX status/aggregation feedback, beacon templating, queue flush, and scheduler queue binding.
- Important symbols/config: old/new flag spaces (`enum iwl_tx_flags`, `enum iwl_tx_cmd_flags`, `enum iwl_tx_cmd_sec_ctrl`), command structs `iwl_tx_cmd_v6`, `iwl_tx_cmd_v9`, and current `iwl_tx_cmd`, status enums `iwl_tx_status`/`iwl_tx_agg_status`, response structs `iwl_tx_resp_v3`/`iwl_tx_resp`, BA notifications, beacon template variants, flush command variants, and `iwl_scd_txq_cfg_cmd`.
- Dependencies/integration: includes `<linux/ieee80211.h>` and provides types reused by other firmware APIs (notably TDLS and beacon handling); sits on the hottest driver/firmware boundary for actual frame transmission and completion handling.
- Risks: command layouts change substantially by API version and device generation (field order, width, meaning of `flags`, offload/security storage, aggregation response behavior); several comments describe subtle length semantics and retry/ACK behavior that callers must honor exactly; many flexible-array structs require version-aware size computation.
- Study notes: separate “submit path” from “response path”; then split submit into v6 legacy, v9 transitional, and v10+ current; beacon/flush/SCD sections are related but distinct auxiliary APIs; for completion handling, remember normal TX responses and compressed BA notifications answer different questions.
