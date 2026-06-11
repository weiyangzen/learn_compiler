# Research: sources/bpf-next/tools/testing/selftests/bpf/bpf_arena_alloc.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_arena_alloc.h`
- Purpose: simple arena-backed page-fragment allocator for BPF programs, with per-CPU current page and offset state.
- Important symbols: `page_frag_cur_page[]`, `page_frag_cur_offset[]`, `bpf_alloc()`, `bpf_free()`, `round_up()`, and use of `bpf_arena_alloc_pages()` / `bpf_arena_free_pages()`.
- Dependencies/integration: depends on `bpf_arena_common.h` for address-space annotations, page size, the global `arena` map symbol, and cast helpers.
- Risks/study notes: allocation granularity is sub-page but free granularity is whole-page reference counting via the trailing 8 bytes. There is no validation that `bpf_free()` is called on an address from this allocator or from the same CPU’s current page.
