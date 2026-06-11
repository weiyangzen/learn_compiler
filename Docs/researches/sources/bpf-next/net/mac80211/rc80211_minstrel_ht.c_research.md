# Research: sources/bpf-next/net/mac80211/rc80211_minstrel_ht.c

Source group: `group-004093-6bba90a23d0b`
Grouped report: `Docs/researches/groups/group-004093-6bba90a23d0b_research.md`

## `sources/bpf-next/net/mac80211/rc80211_minstrel_ht.c`
- Purpose: implements the `minstrel_ht` software rate-control algorithm for HT/VHT plus legacy fallback, including throughput/probability estimation, rate sampling, retry-count tuning, and per-STA rate table generation.
- Important symbols/configuration:
  - Static rate-group tables `minstrel_mcs_groups[]`, `minstrel_cck_bitrates[]`, `minstrel_ofdm_bitrates[]` encode airtime models for HT/VHT/legacy rates.
  - Module param `minstrel_vht_only` suppresses HT groups when VHT is supported.
  - Sampling infrastructure: `sample_table`, `minstrel_sample_seq`, `minstrel_ht_refill_sample_rates()`, and `minstrel_ht_get_sample_rate()`.
  - Statistics/update path: `minstrel_ht_tx_status()` accumulates attempts/success from either legacy `info->status.rates` or newer `st->rates`, periodically triggers `minstrel_ht_update_stats()` and `minstrel_ht_update_rates()`.
  - Capability/update path: `minstrel_ht_update_caps()` populates supported group bitmaps from HT/VHT caps, SGI/BW/STBC/LDPC/SMPS, and initializes overhead estimates.
  - Registration object: `mac80211_minstrel_ht` exports `tx_status_ext`, `get_rate`, `rate_init`, `rate_update`, alloc/free hooks, and expected throughput.
- Dependencies:
  - Consumes the core RC API from `rate.h` and updates installed tables through `rate_control_set_rates()`.
  - Uses internal STA state (`sta_info`, SMPS, aggregates) and hardware feature flags such as `TX_STATUS_NO_AMPDU_LEN`, `SUPPORTS_HT_CCK_RATES`.
  - Optional debugfs support adds `fixed_rate_idx`.
- Integration role: default/high-feature software RC backend for mac80211; it produces per-STA retry chains and reacts to TX feedback.
- Risks:
  - Algorithm state is dense and coupled: group indexing, probability filters, throughput math, and sample scheduling all depend on shared encodings from the header.
  - There are dual TX-status parsing paths (`st->rates` vs `info->status.rates`); behavior changes with driver reporting format.
  - Retry/throughput models are heuristic and use fixed constants like `AVG_AMPDU_SIZE`, `AVG_PKT_SIZE`, `segment_size`; tuning changes can have wide behavioral impact.
- Study notes:
  - Best reading order: static group definitions, support/capability setup, stats update, sample refill, retry computation, final rate-table emission.
  - The algorithm chooses both “best throughput” and “best probability” rates, then reserves sampling opportunities to probe faster/alternative rates.
