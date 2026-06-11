# Research: sources/bpf-next/include/linux/genalloc.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/genalloc.h`
Purpose: generic special-memory allocator API for lockless bitmap-based pools used for device/private/uncached memory regions. Key symbols/configuration: `struct gen_pool`, `gen_pool_chunk`, allocation algorithms (`first_fit`, `best_fit`, alignment/fixed variants), owner-aware alloc/free, DMA helpers, and OF/devm integration. Dependencies/integration: built on spinlocks, atomic availability tracking, custom allocation callbacks, and optional DT lookup; callers pre-create pools and add chunks. Risks/study notes: comments explicitly limit NMI safety to architectures with NMI-safe `cmpxchg`; lockless allocation is only safe when no pool growth occurs, so “can use in NMI” has a strong caveat.
