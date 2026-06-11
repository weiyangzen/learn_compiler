# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/offload.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/offload.h`
Tiny header for protocol-offload notifications used around WoWLAN/D3/offloaded beacon capture.

- Purpose: declares offload subcommand IDs and stored-beacon notification payloads.
- Important symbols: `iwl_prot_offload_subcmd_ids`, `iwl_stored_beacon_notif_common`, versioned beacon notifications `iwl_stored_beacon_notif_v2` and current `iwl_stored_beacon_notif`.
- Dependencies: only Linux types/macros via project includes elsewhere; no direct include here because the structs are self-contained.
- Integration role: used when firmware captures a beacon while host is suspended/offloaded. Common timing/rate/channel metadata is paired with raw beacon bytes, and newer versions add `sta_id`.
- Risks/study notes: `byte_count` is the authoritative payload length while `data` is fixed `MAX_STORED_BEACON_SIZE`; consumers must clamp copies and not trust the frame length blindly. Version choice matters because the newer layout inserts `sta_id` before the payload.
