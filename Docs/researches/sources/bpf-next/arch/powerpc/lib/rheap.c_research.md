# Research: sources/bpf-next/arch/powerpc/lib/rheap.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/lib/rheap.c`
“Remote heap” allocator that tracks ranges in metadata separate from managed memory, suitable for uncached/foreign-endian regions. Important pieces are `rh_info_t` free/taken/empty lists, dynamic growth via `grow()/assure_empty()`, coalescing in `attach_free_block()`, and allocation APIs (`rh_alloc*`, `rh_free`, `rh_attach_region`, `rh_detach_region`). It depends on list APIs, slab allocation, and `asm/rheap.h`; integration role is a generic region allocator with optional early-boot static backing. Risks: no internal locking, many linear scans, slot exhaustion handled weakly, and pointer fixup during growth invalidates cached block pointers.
