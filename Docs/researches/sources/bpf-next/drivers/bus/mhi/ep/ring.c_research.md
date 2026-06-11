# Research: sources/bpf-next/drivers/bus/mhi/ep/ring.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/ep/ring.c`
- Purpose: host-ring caching and endpoint ring bookkeeping for command, channel, and event rings.
- Important symbols: `mhi_ep_ring_start()`, `mhi_ep_update_wr_offset()`, `mhi_ep_ring_add_element()`, `mhi_ep_ring_reset()`, `mhi_ep_ring_addr2offset()`.
- Dependencies/integration: depends on transport callbacks (`read_sync`, `write_sync`), MMIO DB reads, context structures from cached host memory, and delayed work for event-ring interrupt moderation.
- Risks/study notes: ring caches are local mirrors of host memory, so correctness depends on `mhi_ep_cache_ring()` tracking wraparound accurately. Free-space calculation in `mhi_ep_ring_add_element()` is central to event production. Event rings are write-only from the endpoint perspective, so `__mhi_ep_cache_ring()` intentionally skips caching them.
