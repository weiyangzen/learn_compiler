# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tx.h

Source group: `group-002814-a17570126fff`
Grouped report: `Docs/researches/groups/group-002814-a17570126fff_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tx.h`
- Purpose: TX-side public header for MLD code, defining queue state and exported helpers used by other MLD components.
- Important symbols: `IWL_MLD_INVALID_QUEUE`, `IWL_MLD_INVALID_DROP_TX`; `struct iwl_mld_txq` stores FW queue id, stop/full state, pending-add list node, and `tx_request` serialization state; `iwl_mld_init_txq()` and `iwl_mld_txq_from_mac80211()` are core helpers.
- Dependencies: includes `mld.h`; assumes `ieee80211_txq->drv_priv` is sized for `struct iwl_mld_txq`.
- Integration role: documents restart-reset semantics via `struct_group(zeroed_on_hw_restart, ...)` and exposes TX queue lifecycle, send, flush, and notification entry points to the rest of MLD.
- Risks/study notes: callers must respect the `allocated` bit before using `fw_id`; the `drv_priv` cast is ABI-sensitive inside the driver and worth checking against TXQ allocation/setup code elsewhere.
