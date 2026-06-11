# Research: sources/bpf-next/rust/kernel/debugfs.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/debugfs.rs`
- Purpose: high-level Rust DebugFS API for owned directories/files (`Dir`, `File<T>`) and lifetime-tied directory scopes (`Scope<T>`, `ScopedDir`).
- Important symbols/config: heavy `CONFIG_DEBUG_FS` gating; `Dir::create_file` centralizes file construction via `Scope<T>` plus `FileOps<T>`; `Scope<T>` is pinned so attached data never moves before DebugFS entries are removed; `ScopedDir` creates non-owning entries tied to a parent scope.
- Dependencies: delegates behavior to `traits` (`Writer`, `Reader`, `BinaryWriter`, `BinaryReader`), `callback_adapters`, `file_ops`, and `entry`; uses `Arc<Entry>` to keep parent dentries alive and `UserSliceReader` for write callbacks.
- Integration role: primary user-facing layer for kernel Rust code to expose structured DebugFS trees, either with owned file data or scoped references into a shared backing object.
- Risks/study notes: silent failure is deliberate when parent `Arc<Entry>` allocation fails or DebugFS is disabled; drop order in `Scope<T>` is load-bearing (`_entry` before `data`); several safe-but-hidden APIs (`scoped_dir`, `ScopedDir::new`) are footguns because leaking extracted entries prevents cleanup.
