# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/wmi.c

Source group: `group-002771-0a06665cdde6`
Grouped report: `Docs/researches/groups/group-002771-0a06665cdde6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/wmi.c`
- Purpose: host-side implementation of the wil6210 WMI transport and a large slice of WMI policy. It validates/remaps firmware addresses, pushes commands into the mailbox TX ring, receives mailbox RX events, routes them to per-event handlers, and bridges firmware events into cfg80211/netdev/driver state.
- Important symbols/configuration:
  - Module params: `max_assoc_sta`, `agg_wsize`, `led_id`; globals `led_polarity`, `led_blink_time`.
  - Firmware/BAR remap tables: `sparrow_fw_mapping`, `sparrow_d0_mac_rgf_ext`, `talyn_fw_mapping`, `talyn_mb_fw_mapping`, copied into mutable `fw_mapping`.
  - Address helpers: `wmi_addr_remap()`, `wmi_buffer_block()`, `wmi_buffer()`, `wmi_addr()`, `wmi_read_hdr()`.
  - Transport core: `__wmi_send()`, `wmi_send()`, `wmi_call()`, `wmi_recv_cmd()`, `wmi_event_handle()`, `wmi_event_worker()`, `wmi_event_flush()`, `wil_is_wmi_idle()`.
  - Event dispatch table: `wmi_evt_handlers[]` with handlers for ready/connect/disconnect/scan/mgmt/BA/FT/link-stats/link-monitor.
  - Command wrappers cover AP/STA/P2P control, BA setup/teardown, key install/removal, management TX, sched-scan, LED, power-save suspend/resume, EDMA status/desc ring setup, RX offload, temperature, link stats, CQM RSSI.
- Dependencies visible in code:
  - Linux driver/kernel primitives: mutexes, spinlocks, completions, workqueues, timers, wait queues, `__iomem`, endian helpers, `module_param`.
  - Wireless stack APIs: `cfg80211_*`, `ieee80211_*`, `wiphy`, `wireless_dev`, management frame parsing.
  - Driver-local interfaces from `wil6210.h`, `txrx.h`, `wmi.h`, `trace.h`, plus register/MMIO helpers like `wil_r/wil_w`, ring setup, crypto/rx-tx helpers.
- Integration role:
  - Central control-plane boundary between host driver and firmware.
  - Translates asynchronous firmware mailbox traffic into synchronous `wmi_call()` completions when a caller is waiting, otherwise queues work for deferred processing to avoid blocking the IRQ thread.
  - Feeds firmware-derived association, scan, roaming, BA, stats, and suspend/resume outcomes into higher driver state and the Linux wireless stack.
- Risks:
  - Concurrency is delicate: mailbox ring ownership (`sync`), `reply_id/reply_mid` single outstanding synchronous call, deferred event queue, and suspend/resume state bits must stay consistent.
  - ABI correctness depends on exact packed layouts and endian conversions; malformed firmware lengths are checked often, but many handlers still trust embedded offsets after basic validation.
  - Event ordering matters: old reply events are intentionally dropped in `wmi_event_handle()` if a timed-out `wmi_call()` left stale traffic behind.
  - FT path deserves review: `wmi_evt_auth_status()` checks `test_bit(wil_vif_ft_roam, wil->status)` while nearby FT code uses `vif->status`; verify that bit namespace is intentional.
  - `wmi_del_cipher_key()` accepts `key_usage` but does not encode it in the command; that may be protocol-defined, but it is an easy place to misread intent.
  - `wmi_set_ie()` notes a firmware API length-width mismatch in comments; that is ABI-sensitive.
- Study notes:
  - Read the top “theory of operations” comments first; they explain why RX event handling is split between IRQ context and workqueue context.
  - The most important execution paths are `__wmi_send()` and `wmi_recv_cmd()`: they define mailbox semantics, retry behavior, and completion matching.
  - For feature work, locate the wrapper function, then the matching event ID/handler, then the struct definition in `wmi.h`.
