# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/beacon.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/beacon.c`
Implements ath9k beacon lifecycle: queue configuration, beacon frame generation/descriptor setup, slot assignment/removal, CSA completion, and the SWBA tasklet that decides when to transmit or reset. Key symbols are `ath9k_beacon_generate`, `ath9k_beacon_tasklet`, `ath9k_beacon_config`, `ath9k_set_beacon`, slot state in `sc->beacon.*`, and TSF helpers like `ath9k_set_tsfadjust`; `FUDGE` and `BSTUCK_THRESH` shape timing/recovery behavior. It depends on mac80211 beacon helpers, DMA mapping, TX queue/hardware APIs, chanctx/P2P NoA hooks, and calibration reset paths; the tasklet is the integration point between mac80211 beacon content and low-level HW scheduling. Main risks are concurrency around tasklets/locks, DMA/map/unmap correctness, CAB queue flushing with multiple VIFs, and subtle TSF/slot drift when reassigning slots or mixing EDMA, chanctx, IBSS join, and CSA flows.
