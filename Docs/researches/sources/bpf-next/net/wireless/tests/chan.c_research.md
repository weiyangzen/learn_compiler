# Research: sources/bpf-next/net/wireless/tests/chan.c

Source group: `group-004156-e15b43faea1e`
Grouped report: `Docs/researches/groups/group-004156-e15b43faea1e_research.md`

## `sources/bpf-next/net/wireless/tests/chan.c`
- Purpose: KUnit coverage for `cfg80211_chandef_compatible()` and related channel-definition validity logic.
- Important symbols/config: synthetic 6 GHz channels, `struct chandef_compat_case`, parameterized suite `cfg80211-chandef-compat`, and puncturing/320 MHz compatibility cases.
- Dependencies/integration: exercises exported cfg80211 channel helpers only; imports `EXPORTED_FOR_KUNIT_TESTING`.
- Risks/study notes: focuses on compatibility semantics, especially 160/320 MHz primary-channel overlap and puncturing masks. It does not test invalid chandef construction beyond `cfg80211_chandef_valid()` expectations.
