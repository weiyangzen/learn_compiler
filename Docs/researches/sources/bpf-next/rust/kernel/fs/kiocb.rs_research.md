# Research: sources/bpf-next/rust/kernel/fs/kiocb.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/fs/kiocb.rs`
- Purpose: minimal typed wrapper for `struct kiocb`, mainly exposing file private data and `ki_pos`.
- Important symbols: `Kiocb<'a, T>`, `from_raw`, `file`, `ki_pos`, `ki_pos_mut`.
- Dependencies/integration: depends on `bindings::kiocb` layout and `ForeignOwnable` to interpret `private_data` as driver/filesystem-owned Rust data.
- Risks/study notes: very layout-sensitive; safety of `file()` depends on the file’s `private_data` actually being owned as `T`, so this is primarily infrastructure for typed file ops.
