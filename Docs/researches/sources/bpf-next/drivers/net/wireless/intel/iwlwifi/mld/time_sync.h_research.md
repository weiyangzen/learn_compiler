# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/time_sync.h

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/time_sync.h`
- Purpose: header for time-sync state and exported entry points.
- Important symbols: `struct iwl_mld_time_sync_data` with `peer_addr`, `active_protocols`, and queued `frame_list`.
- Integration role: exposes configuration, firmware reprog, deinit, frame interception, and both notification handlers.
- Study notes: no locking details here; those live in the C file via RCU + SKB queue operations.
