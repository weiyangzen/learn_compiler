# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/main.c

Source group: `group-002751-e7a5cd6f70e8`
Grouped report: `Docs/researches/groups/group-002751-e7a5cd6f70e8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/main.c`
- Purpose: general runtime helpers for station tracking, diagnostic window access, event handling, netdevice operations, AP client bookkeeping, multicast filter synchronization, and target stats accumulation.
- Important symbols/config: `ath6kl_find_sta*()` and `ath6kl_add_new_sta()/ath6kl_remove_sta()` maintain AP-side station state in `ar->sta_list`. Cookie helpers (`ath6kl_alloc_cookie`, `ath6kl_free_cookie`) back asynchronous HTC tx bookkeeping. `ath6kl_set_features()` toggles checksum offload by changing WMI RX metadata version. `ath6kl_set_multicast_list()` mirrors Linux multicast subscription state into firmware.
- Dependencies: depends on cfg80211 notification helpers (`cfg80211_new_sta`, `cfg80211_del_sta`, connection/mic failure reporting), WMI control commands, and HIF diag accessors. `ath6kl_read_fwlogs()` uses `target.h` host-interest and debug-log structures.
- Integration role: this file is the main glue between firmware events and kernel networking/cfg80211 state. Ready/connect/disconnect/scan-complete events update flags, queues, carrier state, aggregation state, and userspace notifications. Netdev ops expose the driver to the kernel data path.
- Risks: AP station handling assumes `aid - 1` is a valid array slot in `ath6kl_add_new_sta()`. Diagnostic reads/writes require 4-byte multiples and directly touch target memory. Multicast list programming mutates linked lists while issuing firmware commands; failures can leave host/firmware filter state temporarily divergent. Stats accumulation is additive and assumes event payload layouts are correct.
- Study notes: follow connect/disconnect behavior carefully because several flags (`CONNECTED`, `CONNECT_PEND`, `WMI_READY`, `CLEAR_BSSFILTER_ON_BEACON`) are later consumed by tx/rx and recovery paths. `ath6kl_set_multicast_list()` is also a good place to understand how firmware capability bits alter Linux-facing behavior.
