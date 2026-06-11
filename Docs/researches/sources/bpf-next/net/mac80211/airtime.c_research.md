# Research: sources/bpf-next/net/mac80211/airtime.c

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/airtime.c`
- Purpose: airtime estimation utilities for RX/TX accounting across legacy, HT, VHT, HE, and EHT rates.
- Important symbols/config: large macro-generated `airtime_mcs_groups[]`, `ieee80211_calc_rx_airtime()`, `ieee80211_calc_tx_airtime()`, `ieee80211_calc_expected_tx_airtime()`, and helpers that translate `rate_info` / `ieee80211_tx_rate` into synthetic RX status.
- Dependencies: `net/mac80211.h`, station TX stats, band bitrate tables from `wiphy`, and encoding metadata such as GI, NSS, bandwidth, MCS index.
- Integration role: provides common duration estimates used for airtime fairness/accounting and expected transmission-cost heuristics; supports both reported TX retry chains and station last-rate state.
- Risks/study notes: correctness depends on the macro tables and enum/value alignment comments being true; unsupported/invalid combinations return `0`, so missing metadata silently degrades accounting.
