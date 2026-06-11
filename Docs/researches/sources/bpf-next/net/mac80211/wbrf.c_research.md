# Research: sources/bpf-next/net/mac80211/wbrf.c

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac80211/wbrf.c`
- Purpose: integrates WLAN channel usage with AMD ACPI WBRF band-exclusion producer support.
- Important symbols: `ieee80211_check_wbrf_support()` probes support from the parent device; `get_chan_freq_boundary()` converts center frequency plus width into Hz boundaries; `get_ranges_from_chandef()` maps a `cfg80211_chan_def` into one or two exclusion ranges; `ieee80211_add_wbrf()`/`ieee80211_remove_wbrf()` push add/remove records to ACPI.
- Dependencies: ACPI AMD WBRF API (`acpi_amd_wbrf_*`), cfg80211 chandef width helpers, `ieee80211_local`.
- Integration role: very small platform hook used when channel contexts change so firmware/platform band-exclusion coordination can be updated from WLAN state.
- Risks: correctness depends on width interpretation and center-frequency handling, especially `80P80` dual-range cases. There is no visible error handling around `acpi_amd_wbrf_add_remove()`.
- Study notes: this file is intentionally narrow; understand it as a side-effect bridge from cfg80211 channel definitions to platform frequency-range records.
