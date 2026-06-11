# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/link.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/link.c`
- Purpose: KUnit tests for missed-beacon handling.
- Important symbols: `missed_beacon_cases[]`, stubbed `fake_ieee80211_connection_loss()`, and `test_missed_beacon()`.
- Dependencies/integration: uses synthetic `iwl_missed_beacons_notif` packets and MLO/non-MLO association helpers.
- Risks: current coverage is narrow; EMLSR-specific expectations are still marked TODO and only disconnect/no-disconnect paths are asserted.
- Study notes: confirms missed-beacon logic is expected to act through mac80211 `ieee80211_connection_loss()` rather than direct state mutation in production.
