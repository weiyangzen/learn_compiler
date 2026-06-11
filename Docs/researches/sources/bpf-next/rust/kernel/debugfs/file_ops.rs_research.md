# Research: sources/bpf-next/rust/kernel/debugfs/file_ops.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/debugfs/file_ops.rs`
- Purpose: defines typed `bindings::file_operations` tables for text and binary DebugFS files, plus the glue callbacks that recover `T` from inode/file private data.
- Important symbols/config: `FileOps<T>` stores ops and mode; traits `ReadFile`, `ReadWriteFile`, `WriteFile`, `BinaryReadFile`, `BinaryWriteFile`, `BinaryReadWriteFile` expose static `FILE_OPS`; text reads use `seq_file` (`writer_open`, `writer_act`), text writes use `UserSlice`, binary paths use direct read/write callbacks with `file::Offset`.
- Dependencies: `Writer`, `Reader`, `BinaryWriter`, `BinaryReader`; `SeqFile`, `seq_print!`, `UserSlice`; `callback_adapters::Adapter` for layout adaptation.
- Integration role: ABI boundary between Rust data types and kernel VFS/debugfs callbacks; all `debugfs` constructors select one of these static vtables.
- Risks/study notes: soundness hinges on the invariant that inode/file private data really points to a live `T`; text write paths for read-write files assume `single_open` installed a `seq_file` in `file.private_data`; mode bits (`0o400/0o200/0o600`) are baked into each vtable.
