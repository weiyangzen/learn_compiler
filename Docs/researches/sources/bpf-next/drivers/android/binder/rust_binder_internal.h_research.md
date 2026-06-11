# Research: sources/bpf-next/drivers/android/binder/rust_binder_internal.h

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/rust_binder_internal.h`
- Purpose: internal C header for binderfs-facing types and Rust Binder exported entry points not meant for bindgen input.
- Important symbols: `RUST_BINDERFS_SUPER_MAGIC`, opaque `rust_binder_context`, `binder_device`, `binderfs_mount_opts`, `binderfs_info`, and exported Rust-side show/open/remove symbols.
- Dependencies: used primarily by `rust_binderfs.c`; separates binderfs-private C types from the public Rust/C bridge header.
- Integration role: defines the private data hung off binderfs inodes/superblocks and the C signatures to call into Rust context/process state dump functions.
- Risks: struct ownership comments matter: `binder_device` owns both a context ref and minor allocation; teardown code in `rust_binderfs.c` relies on these semantics.
- Study notes: the split between `rust_binder.h` and this header is deliberate: one is ABI/inspection glue, the other is binderfs integration glue.
