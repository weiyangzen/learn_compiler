# Research: sources/bpf-next/rust/kernel/sync/aref.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/sync/aref.rs`
- Purpose: generic Rust smart pointer for C-style “always refcounted” objects whose refcount already lives inside the object.
- Important symbols: unsafe trait `AlwaysRefCounted`, smart pointer `ARef<T>`, `from_raw`, `into_raw`, `Clone`, `From<&T>`, `Drop`.
- Integration/risk/study notes: this is the bridge for existing `get_`/`put_` patterns without wrapping them in a second Rust refcount. Soundness is entirely delegated to `AlwaysRefCounted` implementers: every instance must truly be refcounted, and `dec_ref` must free on final put.
