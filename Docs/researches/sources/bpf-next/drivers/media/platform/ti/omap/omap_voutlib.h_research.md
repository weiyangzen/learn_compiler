# Research: sources/bpf-next/drivers/media/platform/ti/omap/omap_voutlib.h

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_voutlib.h`
Purpose: public prototypes for the vout utility helpers.

Important symbols/configuration:
- Declares all crop/window/format helpers, raw buffer alloc/free helpers, and DSS version tests.

Dependencies/integration:
- Included by both `omap_vout.c` and `omap_vout_vrfb.c`; this is the common utility contract.

Risks:
- No compile-time documentation of allocator semantics beyond the names; callers must know these are page allocators, not generic DMA allocators.

Study notes:
- Minimal header; use it mainly to trace which helpers are shared across the subsystem.
