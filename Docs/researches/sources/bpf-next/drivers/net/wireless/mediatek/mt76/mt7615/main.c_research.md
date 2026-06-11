# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/main.c

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/main.c`
Purpose: mac80211-facing control-plane implementation for MT7615-family: start/stop, interface and station lifecycle, channel changes, key setup, filtering, BA actions, scanning, ROC, suspend/resume, and `ieee80211_ops` registration.

Important symbols/configuration:
- `mt7615_ops` is the main mac80211 vtable exported at file end.
- `mt7615_start()` / `mt7615_stop()` coordinate firmware PM state, MAC enable, NF measurement enable, delayed work, and band-specific bring-up/teardown.
- Interface handling (`mt7615_add_interface` / `remove_interface`) allocates OMAC and WCID resources, updates masks, and pushes dev/BSS info to firmware.
- `mt7615_set_channel()` applies DCOC/DPD, channel switch, timing, DFS detector state, SKU enable, and counter reset.

Dependencies:
- Extensive use of helpers from `mac.c`, `mcu.c`, mt76 PM/scan/key helpers, and mac80211 callbacks.
- Uses OMAC/WTBL constants and DBDC helpers defined elsewhere.

Integration role:
- This is the policy/control glue between mac80211 and the lower MT7615 subsystems.
- Most externally visible behavior changes land here first, then fan out into MCU or MAC helpers.

Risks:
- Multiple state machines overlap: running/suspend/scan/ROC/PM/DBDC. Ordering bugs here can strand firmware or queues.
- Key handling explicitly refuses some cipher/interface combinations; fallback behavior depends on mac80211 software crypto expectations.
- `get_omac_idx()` and interface-mask allocation encode hardware slot policy; resource exhaustion is possible even below mac80211 interface limits.

Study notes:
- Read with `init.c` and `mcu.c`: `main.c` decides when operations happen, the others define how.
- The `ieee80211_ops` table is the best high-level map of driver responsibilities.
