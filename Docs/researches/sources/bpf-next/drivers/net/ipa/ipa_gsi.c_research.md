# Research: sources/bpf-next/drivers/net/ipa/ipa_gsi.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_gsi.c`
- Thin adapter layer from generic GSI callbacks into IPA endpoint handling and network queue accounting.
- Important symbols: `ipa_gsi_trans_complete()` and `ipa_gsi_trans_release()` map `trans->channel_id` through `ipa->channel_map` into `ipa_endpoint_*`; `ipa_gsi_channel_tx_queued()`/`_completed()` update Linux netdev BQL-style queue accounting when an endpoint is attached to a netdev.
- Risks/study notes: correctness depends on `ipa->channel_map[channel_id]` being initialized for all AP-owned channels before callbacks fire; `ipa_gsi_endpoint_data_empty()` defines “empty” only as `GSI_EE_AP && !tlv_count`, so non-AP entries are never considered empty.
