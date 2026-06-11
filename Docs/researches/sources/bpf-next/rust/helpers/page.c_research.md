# Research: sources/bpf-next/rust/helpers/page.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/page.c`
Purpose: Exposes page allocation, local mapping, and optional NUMA-id lookup.

Important symbols/configuration: `rust_helper_alloc_pages`, `kmap_local_page`, `kunmap_local`, `page_to_nid` under `!NODE_NOT_IN_PAGE_FLAGS`.

Dependencies/integration: Foundation for Rust page abstractions and vmalloc-page iteration.

Risks: Page mapping APIs are preemption/context-sensitive. `page_to_nid` availability varies by architecture/config.

Study notes: Relevant when reading `kernel/alloc/allocator.rs` and page-iterator code.
