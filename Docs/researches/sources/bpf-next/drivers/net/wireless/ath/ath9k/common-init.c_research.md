# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/common-init.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/common-init.c`
Builds the static channel/rate tables and HT capability descriptors used to advertise hardware support to mac80211. Key symbols are the 2 GHz/5 GHz channel tables, `ath9k_legacy_rates`, `ath9k_cmn_init_channels_rates`, `ath9k_cmn_setup_ht_cap`, and `ath9k_cmn_reload_chainmask`; chip revision checks cap stream count and HT features. It depends on `ath_hw` capabilities, mac80211 band/rate structures, and chainmask counting from common code; it is the bridge from hardware caps to wiphy-visible channel/rate/HT data. Risks are mostly capability-mapping errors: incorrect stream caps, wrong band/rate slicing, or stale static tables would misrepresent hardware to upper layers.
