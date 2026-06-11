# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/debugfs.c

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/debugfs.c`
Purpose: debugfs exposure for wl1251 firmware statistics and a few driver TX counters/queue-state values.

Important symbols/configuration: macro families generate many read-only debugfs files over `wl->stats.fw_stats`; `wl1251_debugfs_update_stats()` wakes the device from ELP, refreshes firmware stats at most once per `WL1251_DEBUGFS_STATS_LIFETIME`, and re-sleeps; additional files expose `tx_queue_len`, `tx_queue_status`, `retry_count`, and `excessive_retries`; `wl1251_debugfs_init/exit/reset` manage lifecycle.

Dependencies: debugfs, sk_buff queue helpers, wl1251 power-save wake/sleep helpers, ACX statistics retrieval.

Integration role: operator/developer observability layer for live firmware and queue behavior.

Risks: stats reads take mutex + device wakeup, so debugfs access is not free; file creation/removal is repetitive and macro-driven, which is easy to drift; the root directory uses `KBUILD_MODNAME`, so naming is module-wide rather than per-device.

Study notes: the generated files map directly onto `struct acx_statistics` members from `acx.h`; this file is valuable for understanding which firmware counters the driver considers operationally interesting.
