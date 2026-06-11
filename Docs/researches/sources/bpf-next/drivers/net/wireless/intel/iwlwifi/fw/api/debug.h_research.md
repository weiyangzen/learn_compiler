# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/debug.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/debug.h`
Defines DEBUG_GROUP and related legacy debug ABI: memory read/write commands, shared-memory configuration responses, MFUART notifications, trace markers, DBGC buffer allocation, dump-complete signaling, host event filtering, TAS status responses, and firmware debug config tokens. Important structures are `iwl_dbg_mem_access_cmd/rsp`, `iwl_shared_mem_cfg{,_v2}`, `iwl_buf_alloc_cmd`, `iwl_mvm_marker`, and `iwl_tas_status_resp`. Integration spans both diagnostic tooling and core bring-up paths that query shared memory; key risks are version selection, raw memory access safety, and packed buffer-fragment/address handling.
