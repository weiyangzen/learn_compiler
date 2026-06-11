# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/txrx.h

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/txrx.h`
Purpose: public datapath interface and TX-policy cache definitions for the CW1200 driver.

Important symbols/configuration: `struct tx_policy` is a compact retry-table representation (`tbl/raw`, `defined`, `usage_count`, `retry_count`, `uploaded`); `struct tx_policy_cache` stores 8 cache entries with `used`/`free` LRU-style lists guarded by `lock`; exports TX/RX entry points, key helpers, and link-ID work functions; `CW1200_LINK_ID_GC_TIMEOUT` fixes AP link-ID GC cadence.

Dependencies: depends on forward-declared CW1200, WSM, sk_buff, mac80211, and Linux list/spinlock types.

Integration role: binds the datapath implementation to the rest of the driver by exposing queue/policy, RX/TX callback, and security/link-ID management APIs.

Risks: cache size is fixed at 8, so firmware retry-policy pressure is part of the design; ABI/layout of `struct tx_policy` matters because `txrx.c` compares raw bytes and uploads packed tables directly.

Study notes: read this with `txrx.c`; the header is small but it reveals the firmware-facing retry-policy model and which TX/RX/link-ID functions are intended as cross-module hooks.
