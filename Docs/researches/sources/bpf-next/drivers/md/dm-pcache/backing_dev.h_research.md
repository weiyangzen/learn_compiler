# Research: sources/bpf-next/drivers/md/dm-pcache/backing_dev.h

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/backing_dev.h`
- Purpose: interface and data structures for pcache backing-device requests.
- Important symbols: `struct pcache_backing_dev_req`, `struct pcache_backing_dev`, `struct pcache_backing_dev_req_opts`, request-type constants, inline `backing_dev_req_coalesced_max_len()`.
- Dependencies/integration: ties together `bio`, pcache requests, worklists, mempools, and the backing device’s `dm_dev`; the inline helper checks vmalloc page-map continuity for request coalescing.
- Risks/study notes: the request union is a key design point: one path retains an upper request reference, the other owns explicit bvec storage. Study ownership rules alongside `backing_dev_req_end()` in the `.c` file.
