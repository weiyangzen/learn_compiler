# Research: sources/bpf-next/fs/netfs/fscache_volume.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/fscache_volume.c`
Purpose: volume-level cache object management, parallel to cookie management but one layer up. Important symbols: volume hash table/list, `__fscache_acquire_volume()`, `fscache_create_volume()`, `fscache_begin_volume_access()/end_volume_access()`, `__fscache_relinquish_volume()`, `fscache_withdraw_volume()`, and worker `fscache_create_volume_work()`. Dependencies/integration: depends on cache lookup/access functions, backend volume ops (`acquire_volume`, `free_volume`), and procfs visibility; cookies hold volume refs and increment `volume->n_cookies`. Risks are collision handling via flag/wait-bit protocol, lifetime coupling between cache/volume/cookie refs, and the intentional artificial `n_accesses` pin model during cache liveness transitions.
