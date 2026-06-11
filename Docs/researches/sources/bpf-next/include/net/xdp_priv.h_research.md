# Research: sources/bpf-next/include/net/xdp_priv.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/xdp_priv.h`

- Purpose: private internal type for XDP memory allocator registry entries.
- Important symbols/configuration: `struct xdp_mem_allocator` stores `xdp_mem_info`, allocator/page_pool union, rhashtable node, and RCU head.
- Dependencies: `rhashtable`, `page_pool`, `xdp.h`.
- Integration role: shared only because tracing or internal core files need the concrete allocator object shape.
- Risks/study notes: comments say it is private to `net/core/xdp.c`; external use would be layering leakage.
