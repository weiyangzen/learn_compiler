# Research: sources/bpf-next/rust/kernel/interop/list.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/interop/list.rs`
- Purpose: typed read-side wrappers for C `list_head` intrusive circular lists, including pinned sentinel initialization and typed iteration.
- Important symbols: `CListHead`, `CList<T, OFFSET>`, `CListIter`, `clist_create!`.
- Dependencies/integration: depends on raw `bindings::list_head`, `INIT_LIST_HEAD`, and offset-based reinterpretation of C structs via transparent Rust wrappers.
- Risks/study notes: no concurrent mutation is allowed during borrowed iteration; correctness depends on the supplied `OFFSET` and wrapper layout; `is_linked` treats a self-pointing sentinel as empty.
