# Research: sources/bpf-next/drivers/net/ipa/ipa_endpoint.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_endpoint.c`
- Core endpoint lifecycle and data-path implementation for IPA: validates endpoint descriptors, programs per-endpoint hardware registers, manages RX buffer replenishment, parses RX/status payloads, drives suspend/resume/reset, and exposes setup/enable/teardown entry points used by `ipa_main`, `ipa_modem`, `ipa_interrupt`, and GSI callbacks.
- Important symbols: `ipa_status_extract()` decodes 8-word IPA status records with IPA-version-specific field layouts; `ipa_endpoint_init_*()` family writes `ENDP_*` registers for checksum/QMAP/aggregation/HOLB/DMA/seq/status/resource-group behavior; `ipa_endpoint_skb_tx()`, `ipa_endpoint_replenish()`, `ipa_endpoint_trans_complete()`, and `ipa_endpoint_trans_release()` bridge sk_buffs/pages to GSI transactions.
- Risks/study notes: logic is heavily version-gated (`IPA_VERSION_4_0/4_2/4_5/5_0` boundaries matter); `ipa_qtime_val()`’s v5.0 “10 ms granularity” branch divides by `100`, which does not match the comment; `hol_block_timer_encode()` computes `select` but encodes constant `1`; `ipa_endpoint_status_tag_valid()` treats any nonzero `STATUS_MASK` as “valid tag” instead of checking `IPA_STATUS_MASK_TAG_VALID`; `ipa_endpoint_status_parse()` lacks an explicit `len <= resid` check before subtracting, so malformed status data would be worth auditing.
