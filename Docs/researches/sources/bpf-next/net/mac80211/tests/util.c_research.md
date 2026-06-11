# Research: sources/bpf-next/net/mac80211/tests/util.c

Source group: `group-004096-0a8cff121c31`
Grouped report: `Docs/researches/groups/group-004096-0a8cff121c31_research.md`

## `sources/bpf-next/net/mac80211/tests/util.c`
- Purpose: Shared KUnit fixture builder for mac80211 tests, constructing a minimal `ieee80211_sub_if_data`/`wiphy` environment with basic 2.4 GHz and 5 GHz band capabilities.
- Important symbols: `t_sdata_init()` allocates and wires `struct t_sdata`; `t_sdata_exit()` frees the per-band channel/rate arrays and top-level objects. `channels_2ghz[]`, `channels_5ghz[]`, `bitrates[]`, and `sband_capa_5ghz[]` are the core canned capability datasets.
- Configuration: The fixture sets station mode (`NL80211_IFTYPE_STATION`), creates `deflink`, installs 2 GHz and 5 GHz `supported_band` entries, enables HT on non-6 GHz bands, VHT only on 5 GHz, and installs HE/EHT iftype capability data with up to 4 NSS.
- Dependencies: Linux/mac80211 headers plus KUnit and `util.h`. Uses helpers/macros such as `kzalloc_obj`, `kmemdup`, `cpu_to_le16`, and `ieee80211_set_sband_iftype_data()`.
- Integration role: Lets unit tests exercise internal mac80211 code that expects realistic `wiphy`, band, rate, and capability wiring without a full device or hwsim instance.
- Risks: There is duplicated `bitrates` allocation before and inside the band `switch`, so the first per-band allocation is overwritten and leaked within this fixture. Coverage is also intentionally narrow: only 2 GHz and limited 5 GHz channels are present, with no 6 GHz band fixture.
- Study notes: The large `sband_capa_5ghz[]` block is effectively a reusable capability template; it mirrors hwsim-derived HE/EHT advertisement structure and is useful for understanding how tests expose advanced PHY support.
