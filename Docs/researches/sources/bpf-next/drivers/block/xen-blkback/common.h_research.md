# Research: sources/bpf-next/drivers/block/xen-blkback/common.h

Source group: `group-001069-badec2ec3b93`
Grouped report: `Docs/researches/groups/group-001069-badec2ec3b93_research.md`

## `sources/bpf-next/drivers/block/xen-blkback/common.h`
Purpose: shared ABI and internal structure definitions for the Xen block backend.

Important symbols/configuration:
- Protocol/ABI definitions for native, x86_32, and x86_64 frontend request layouts.
- Ring type declarations via `DEFINE_RING_TYPES(...)` and `union blkif_back_rings`.
- Core backend structs: `xen_vbd`, `persistent_gnt`, `xen_blkif_ring`, `xen_blkif`, `grant_page`, `pending_req`, `phys_req`.
- Limits/macros: `MAX_INDIRECT_SEGMENTS`, `MAX_INDIRECT_PAGES`, `INDIRECT_PAGES()`, `XEN_BLKIF_REQS_PER_PAGE`.

Dependencies:
- Pulls in Xen public interfaces (`ring.h`, `blkif.h`, protocol headers), Linux block APIs, grant-table APIs, and workqueue/waitqueue primitives.
- Externally references XenBus/backend helpers implemented elsewhere.

Integration role:
- Defines the data model used by `blkback.c`: per-ring worker state, pending-request pools, grant tracking, and protocol conversion structures.
- Also codifies frontend/backend wire compatibility, especially for indirect requests and 32-bit/64-bit packed layouts.

Risks:
- Packed protocol structs are ABI-sensitive; field offsets matter and are preserved with explicit padding.
- `pending_req` is large and fixed-size, with arrays sized to `MAX_INDIRECT_SEGMENTS`; changes here affect memory footprint and batching assumptions.
- Backend refcounting uses `xen_blkif_get()`/`xen_blkif_put()` macros that schedule deferred free work, so lifetime is asynchronous.

Study notes:
- This header is the schema map for the backend: read it before `blkback.c`.
- `xen_blkif_ring` explains why request processing, grant caches, page caches, and stats are all ring-local.
- The packed request structs are the visible contract with Xen frontends; the backend code mostly translates from these into `phys_req` plus Linux bios.
