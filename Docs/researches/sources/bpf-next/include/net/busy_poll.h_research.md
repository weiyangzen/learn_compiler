# Research: sources/bpf-next/include/net/busy_poll.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/busy_poll.h`
Purpose: inline helpers and declarations for low-latency busy polling around NAPI/socket receive paths.

Important symbols/configuration: `MIN_NAPI_ID`, `napi_id_valid()`, `BUSY_POLL_BUDGET`, sysctl externs `sysctl_net_busy_read` / `sysctl_net_busy_poll`, socket eligibility helper `sk_can_busy_loop()`, NAPI loop declarations, time helpers `busy_loop_current_time()`, timeout helpers, and propagation helpers `skb_mark_napi_id()`, `sk_mark_napi_id()`, `sk_mark_napi_id_set()`, `sk_mark_napi_id_once()`.

Dependencies: netdevice/NAPI/GRO types, scheduler timing/signal helpers, socket fields like `sk_ll_usec`, `sk_napi_id`, `sk_prefer_busy_poll`, `sk_busy_poll_budget`, and queue-mapping helpers `sk_rx_queue_update/set()`.

Integration role: shared utility layer used by transport/protocol code and drivers to connect packets, sockets, and NAPI instances so userspace polling can actively drive packet processing on the “right” NAPI context.

Risks: behavior is highly config- and timing-dependent. The time arithmetic uses shifted nanoseconds and `time_after()`, so units must stay consistent. NAPI ID propagation is performance-critical and concurrency-sensitive; overwriting a valid `skb->napi_id` is explicitly avoided.

Study notes: read the file as two halves: config-enabled public declarations, then small inline propagation/timeout helpers. The core abstraction is “remember which NAPI instance serviced this flow, then busy-poll it later.”
