# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/testmode.c

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/testmode.c`
- Purpose: nl80211 testmode command/dump handling for MT7921 RF test operations.
- Important symbols/deps: Local attrs are `MT7921_TM_ATTR_SET/QUERY/RSP`; `mt7921_tm_set()` switches between normal/testmode, disables runtime PM before entering testmode, and sends `MCU_CE_CMD(TEST_CTRL)`; `mt7921_tm_query()` sends the same command and unmarshals `mt7921_rftest_evt`.
- Integration/risk/study: The entry points `mt7921_testmode_cmd()` and `mt7921_testmode_dump()` require the device to be running and monitor mode enabled. Visible behavior is intentionally narrow: command path only accepts nested `SET`, dump path only accepts nested `QUERY`, and everything else returns `-EINVAL`.
