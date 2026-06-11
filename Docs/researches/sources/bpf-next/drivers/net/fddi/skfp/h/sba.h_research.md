# Research: sources/bpf-next/drivers/net/fddi/skfp/h/sba.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/sba.h`
- Purpose/integration: state structs for full SBA allocator (`#ifdef SBA`) and always-built ESS-side allocation state (`struct s_ess`).
- Important symbols/deps: SBA side models nodes, sessions, and timer cells for allocator bookkeeping; ESS side tracks `sync_bw_available`, local-SBA mode, pending reply mbuf, computed `sync_bw`, and last allocation transaction ID.
- Risks/study notes: most of the heavy allocator structures are dead in this configuration because `SBA` is off, but `s_ess` is live because `ESS` is on; code reading this header must distinguish compile-time presence carefully.
