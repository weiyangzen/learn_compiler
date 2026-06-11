# Research: sources/bpf-next/rust/kernel/debugfs/entry.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/debugfs/entry.rs`
- Purpose: minimal owned wrapper around raw DebugFS dentries, handling creation and `debugfs_remove` on drop.
- Important symbols/config: `Entry<'a>` stores raw `*mut dentry`, optional owning parent `Arc<Entry<'static>>`, and a lifetime marker for non-owning parent relationships; constructors split into dynamic owned forms (`dynamic_dir`, `dynamic_file`) and borrowed-lifetime forms (`dir`, `file`).
- Dependencies: raw bindings `debugfs_create_dir`, `debugfs_create_file_full`, `debugfs_remove`; tied to `FileOps<T>` and `Arc`.
- Integration role: low-level lifetime anchor under `Dir`, `Scope`, and `ScopedDir`; all higher APIs rely on `Entry` for actual filesystem node ownership.
- Risks/study notes: type invariant allows null and error pointers in addition to live dentries, so callers must not assume success from creation; destructor always calls `debugfs_remove`, relying on C API tolerance for null/error values.
