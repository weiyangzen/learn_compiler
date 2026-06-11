# Research: sources/bpf-next/rust/proc-macro2/marker.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/proc-macro2/marker.rs`
- Purpose: defines zero-sized `ProcMacroAutoTraits(PhantomData<Rc<()>>)` and `MARKER` constant to force proc-macro2 public types to inherit desired auto-trait behavior (`!Send`/`!Sync`-like via `Rc`) while remaining unwind-safe.
- Integration: embedded in `TokenStream`, `Span`, `LexError`, `Ident`, `Literal`, iterator wrappers; optional `Eq`/`PartialEq` derive is cfg-controlled for semver-exempt builds.
- Risks / study notes: this file is central to thread-safety semantics despite having little code; changing the marker type would silently alter auto traits across the crate.
