# Research: sources/bpf-next/net/ipv4/inet_timewait_sock.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/inet_timewait_sock.c`
- Purpose: generic TIME_WAIT socket management, including hashdance from full socket to timewait socket, bind-hash participation, timer scheduling, and netns purge.
- Important symbols: `inet_twsk_bind_unhash()` detaches TIME_WAIT entries from bind/bind2 buckets; `inet_twsk_hashdance_schedule()` publishes the new timewait socket into ehash and bind owners; `inet_twsk_alloc()` clones the minimal connection identity needed for TIME_WAIT handling.
- Timer path: `tw_timer_handler()` calls `inet_twsk_kill()`, while `__inet_twsk_schedule()` arms or rearms expiry and updates TIME_WAIT statistics/counters.
- Dependencies and integration: relies on `inet_hashtables`, TCP destruction helpers, bind bucket ownership lists, per-protocol timewait slabs, and `psp_twsk_init()`.
- Concurrency risks: refcount publication is deliberate (`tw_refcnt` set after initialization, before RCU publication); `inet_twsk_deschedule_put()` takes the ehash lock specifically to synchronize against the small window between publication and timer arm.
- Study notes: the file preserves bound-port visibility for TIME_WAIT sockets by keeping them in bind hash owners, which matters for later uniqueness checks and reuse decisions.
