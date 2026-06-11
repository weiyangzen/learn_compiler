# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/testmode.h

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/testmode.h`
- Purpose: ABI definition for mt76 testmode netlink attributes, stats attributes, RX metadata attributes, and abstract test states/tx modes.
- Important symbols/integration: `enum mt76_testmode_attr`, `enum mt76_testmode_stats_attr`, `enum mt76_testmode_rx_attr`, `enum mt76_testmode_state`, `enum mt76_testmode_tx_mode`, plus exported `mt76_tm_policy`. Risks/study notes: this is effectively userspace-facing API surface; attribute numbering and meaning are stability-sensitive.
