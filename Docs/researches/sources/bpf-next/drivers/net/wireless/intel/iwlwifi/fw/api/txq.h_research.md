# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/txq.h

Source group: `group-002806-3177545d8fc6`
Grouped report: `Docs/researches/groups/group-002806-3177545d8fc6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/txq.h`
- Purpose: TX queue allocation/configuration ABI plus canonical queue/fifo numbering for DQA and newer scheduler layouts.
- Important symbols/config: `enum iwl_mvm_dqa_txq` reserves queue IDs for command, aux, P2P, gcast, management, probe response, and data pools; `enum iwl_mvm_tx_fifo`, `iwl_gen2_tx_fifo`, `iwl_bz_tx_fifo` describe FIFO namespaces; `struct iwl_tx_queue_cfg_cmd/rsp` configures hardware queue backing memory and returns assigned queue/write pointer.
- Dependencies/integration: depends only on standard types/macros here, but these constants are coupled to the scheduler/transport code and referenced by TX path setup and firmware queue provisioning.
- Risks: reserved queue numbers are policy, not just numbering, so misuse can starve critical traffic classes; `cb_size` is encoded as exponent-minus-3 rather than a raw size; default queue sizes vary by PHY generation (`DEFAULT`, `HE`, `EHT`), so wrong selection affects capacity and firmware expectations.
- Study notes: distinguish logical queue pools (`iwl_mvm_dqa_txq`) from FIFO classes (`iwl_mvm_tx_fifo` and later gen enums); the config command is narrow but critical because it binds DMA memory shape to firmware queue state.
