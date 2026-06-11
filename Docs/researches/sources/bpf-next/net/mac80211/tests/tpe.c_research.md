# Research: sources/bpf-next/net/mac80211/tests/tpe.c

Source group: `group-004096-0a8cff121c31`
Grouped report: `Docs/researches/groups/group-004096-0a8cff121c31_research.md`

## `sources/bpf-next/net/mac80211/tests/tpe.c`
- Purpose: KUnit coverage for 6 GHz TPE handling logic, specifically subchannel offset calculation and PSD array reordering across channel-width translations.
- Important symbols: `subchan_offset_cases[]` drives `ieee80211_calc_chandef_subchan_offset()`, and `psd_reorder_cases[]` drives `ieee80211_rearrange_tpe_psd()`. `KUNIT_ARRAY_PARAM_DESC(...)` generates parameterized test inputs from the case arrays.
- Configuration/data model: Uses static synthetic 6 GHz channels (`chan6g_1`, `chan6g_33`, `chan6g_61`) and explicit `cfg80211_chan_def` initializers for `20`, `40`, `160`, `320`, and `80P80` widths. PSD tests encode expected masking with `127` sentinels in unused entries.
- Dependencies: `kunit/test.h`, internal mac80211 declarations from `../ieee80211_i.h`, and exported-for-test helpers via `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")`.
- Integration role: Serves as regression coverage for channel-layout sensitive parsing/reordering logic used when applying transmitted power envelope constraints to actual operating bandwidth.
- Risks: Test data intentionally includes comments noting some `80+80` definitions are “not really valid”; that is fine for unit isolation, but it means these tests validate algorithmic behavior more than standards-valid end-to-end configurations.
- Study notes: The expected offsets encode the channel packing model directly; the PSD reorder cases are the best quick reference for how an AP-wide PSD map is cropped or rotated when the used chandef is a subset of the AP chandef.
