# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/cfp.c

Source group: `group-002827-05e49c8a4f3f`
Grouped report: `Docs/researches/groups/group-002827-05e49c8a4f3f_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/cfp.c`
- Purpose: channel/frequency/power/rate utility layer; contains regulatory region mapping, static supported-rate tables, and data-rate conversion helpers.
- Important symbols/config:
  - Hardcoded power defaults (`MWIFIEX_TX_PWR_*`), legacy/ad-hoc/supported rate arrays, HT/VHT MCS rate tables, `region_code_mapping_t`.
  - Key helpers: `mwifiex_11d_code_2_region()`, `mwifiex_index_to_data_rate()`, `mwifiex_index_to_acs_data_rate()`, `mwifiex_get_cfp()`, `mwifiex_get_supported_rates()`, `mwifiex_get_rates_from_cfg80211()`.
- Dependencies visible here:
  - Pulls cfg80211 band/channel data from `priv->wdev.wiphy`.
  - Consumes adapter capability flags such as `is_hw_11ac_capable`, `user_dev_mcs_support`, `config_bands`, `fw_bands`, `adhoc_start_band`.
- Integration role:
  - Supplies rate and band translation used by scan, association, and stats/reporting code.
  - Converts region codes from firmware/HW spec into alpha2-like strings for regulatory use.
  - `mwifiex_get_cfp()` ties firmware-facing channel/power tuples back to cfg80211 channel tables.
- Risks:
  - Extensive hardcoded rate/band tables; correctness depends on matching firmware semantics exactly.
  - Many fallbacks silently coerce to rate index 0/default values.
  - `mwifiex_get_supported_rates()` relies on exhaustive `config_bands` switch coverage; unseen combinations may degrade to missing rates.
- Study notes:
  - Read alongside `cfg80211.c` channel/rate advertisement and `cmdevt.c` HW-spec parsing.
  - `ht_info` bit interpretations differ between 11ac and non-11ac helpers; keep the two decoding paths separate.
