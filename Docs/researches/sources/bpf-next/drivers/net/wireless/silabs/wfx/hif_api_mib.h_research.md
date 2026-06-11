# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_api_mib.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_api_mib.h`
- Purpose: firmware MIB namespace and payload structs for configuration/state operations outside the command set.
- Important symbols: `enum wfx_hif_mib_ids`, operational power mode, RX/beacon filter types, extended counters, template frame, association mode, U-APSD, retry policy structs, MFP policy, keepalive, and ARP filter entries.
- Integration/risk/study notes: used heavily by `hif_tx_mib.c` and debugfs counter reads. Risks are size-sensitive variable-length structs (`*_table`, retry policy arrays, template frames) and version-sensitive MIB ID selection handled elsewhere.
