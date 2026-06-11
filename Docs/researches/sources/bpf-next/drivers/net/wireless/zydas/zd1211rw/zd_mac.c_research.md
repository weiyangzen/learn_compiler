# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_mac.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_mac.c`
- Purpose: mac80211-facing layer implementing device bring-up/teardown, rate/channel tables, TX control-set construction, RX parsing, ACK tracking, beacon programming, filter/multicast setup, and periodic housekeeping.
- Important symbols: `zd_ops`, `zd_rates[]`, `zd_retry_rates[]`, `zd_channels[]`, `zd_op_start()/stop()`, `zd_mac_config_beacon()`, `filter_ack()`, `zd_mac_rx()`, `zd_restore_settings()`, `link_led_handler()`, `beacon_watchdog_handler()`.
- Dependencies/integration: drives `zd_chip` for hardware changes, consumes USB callbacks (`zd_mac_tx_failed()`, `zd_mac_tx_to_dev()`), and exports `ieee80211_ops` to mac80211; regulatory hints come from EEPROM regdomain -> alpha2 mapping.
- Risks: ACK matching is heuristic and queue-order sensitive; RX handling intentionally reads some flags without locking; beacon semaphore stalls trigger a device reset; `stats.rate_idx` is only set on a rate-table match, so malformed/unknown rates may report a default zeroed index.
- Study notes: start path is `enable_int -> basic rates/filter/hash -> radio on -> RX/TX on -> hwint on`; AP/IBSS/mesh paths reuse beacon programming plus a watchdog that restarts beacon state if `INT_CFG_NEXT_BCN` stops arriving.
