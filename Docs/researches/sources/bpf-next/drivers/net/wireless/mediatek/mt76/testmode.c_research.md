# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/testmode.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/testmode.c`
- Purpose: generic NL80211 testmode implementation for mt76, including parameter parsing, state transitions, synthetic TX frame generation, and stats dumping.
- Important symbols/integration: `mt76_tm_policy`, `mt76_testmode_alloc_skb`, `mt76_testmode_tx_init/start/stop`, `mt76_testmode_set_state`, `mt76_testmode_cmd`, and `mt76_testmode_dump`; it depends on per-driver `test_ops`, mac80211 tx metadata, and normal TX worker scheduling. Risks/study notes: only legacy/HT/VHT TX rate setup is interpreted locally, HE mode selection is mostly deferred to driver-specific handling; large test frames are emitted via frag lists, and state changes must unwind `TX_FRAMES` cleanly to avoid leaked pending work.
