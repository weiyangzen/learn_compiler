# Research: sources/bpf-next/security/selinux/ss/ebitmap.h

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/ebitmap.h`
Purpose: declares the sparse bitmap data structures, bit-iteration macros, and primitive node operations.

Important symbols/configuration: `EBITMAP_NODE_SIZE` varies by `CONFIG_64BIT`; derived constants define per-node capacity and indexing; inline helpers implement iteration (`ebitmap_for_each_positive_bit`), initialization, and node bit get/set/clear.

Dependencies/integration: includes NetLabel types because the API optionally exposes category-map conversion; heavily used by MLS and policy symbol tables.

Risks/study notes: several helpers assume callers pass valid bit positions and node coverage, enforced with `BUG_ON`; iteration semantics depend on `highbit` and linked-node ordering remaining consistent.
