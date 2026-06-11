# Research: sources/bpf-next/rust/kernel/debugfs/callback_adapters.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/debugfs/callback_adapters.rs`
- Purpose: zero-cost adapters that let callers supply read/write behavior as non-capturing callbacks instead of implementing `Reader`/`Writer` directly.
- Important symbols/config: unsafe `Adapter` trait enables `FileOps<T>::adapt()` to reinterpret adapter-wrapped types as their inner layout; `WritableAdapter<D, W>` adds `Reader`; `FormatAdapter<D, F>` adds `Writer`; `NoWriter<D>` preserves layout for write-only callback cases.
- Dependencies: depends on `Writer`, `Reader`, `fmt`, `UserSliceReader`, and `Deref`; consumed by `debugfs.rs` and `file_ops.rs`.
- Integration role: bridges API ergonomics and static file-op tables, allowing file-op vtables to be defined for adapter types and then cast back to backing data types.
- Risks/study notes: correctness depends on `#[repr(transparent)]` layout and the “callback type is inhabited ZST” invariant; `materialize_zst` is unsafe and only sound because callers promise function-item/non-capturing-closure types.
