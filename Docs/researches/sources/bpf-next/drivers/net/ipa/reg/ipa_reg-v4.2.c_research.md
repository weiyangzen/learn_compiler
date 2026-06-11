# Research: sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v4.2.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v4.2.c`
- Purpose: IPA v4.2 register map.
- Important symbols/config: adds explicit `FILT_ROUT_HASH_EN` plus `FILT_ROUT_HASH_FLUSH`; endpoint status lacks combined hash-config register entirely in this file; `IPA_TX_CFG`, `FLAVOR_0`, `IDLE_INDICATION_CFG` are present; many global config bits match early v4 family.
- Integration: important companion to `ipa_table_hash_support()`, which disables hashed-table support specifically for `IPA_VERSION_4_2` despite the presence of hash-related registers here.
- Risks/study note: visible mismatch between register presence and higher-level feature enablement is a key subtlety; the driver does not treat “register exists” as “feature supported”.
