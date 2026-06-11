# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/main.c

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/main.c`
- Purpose: main mac80211 integration layer and driver lifecycle manager. It wires the device into `ieee80211_ops`, owns queue/VIF/AMPDU state transitions, handles restart logic, registration, EEPROM parsing, and optional subsystems like LEDs/WPS/HWRNG/debugfs.
- Module parameters matter globally: `nohwcrypt` disables HW crypto offload; `noht` disables aggregation/HT features. Static rate tables, channel tables, and HT capability templates define what gets exposed once EEPROM/firmware permit it.
- Runtime control is concentrated in mac80211 ops: `start/stop`, interface add/remove, config/filter updates, key management, survey/stat collection, station lifecycle, AMPDU actions, and flush semantics. `carl9170_restart()` plus `carl9170_restart_work()` provide recovery from firmware/PHY/USB failures.
- VIF handling is a key architectural constraint: only one main interface drives hardware operating mode; others become “slave” ACK-table entries. `carl9170_op_add_interface()` / `remove_interface()` maintain `vif_bitmap`, `vif_list`, per-VIF beacon state, and sequence-table reset.
- Registration path: `carl9170_alloc()` creates `ieee80211_hw`, initializes queues/work items/locks, and sets feature flags. `carl9170_register()` reads/parses EEPROM, initializes regulatory state, registers with mac80211, then hooks debugfs/LED/WPS/HWRNG conditionally.
- Risks/study notes: this file is concurrency-heavy, combining mutexes, spinlocks, RCU, atomics, completions, and delayed work. It also mutates static band capability structs during EEPROM parsing, which is subtle global state if multiple devices ever coexist.
