# Research: sources/bpf-next/drivers/android/binder/rust_binder_main.rs

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/rust_binder_main.rs`
- Purpose: Rust module entry point, module wiring, core `DeliverToRead` abstraction, binderfs file-operation shims, stats/state dump entry points, and exported layout constants.
- Important symbols: `module!`, `RUST_BINDER_LAYOUT`, `BinderReturnWriter`, `DeliverToRead`, `DTRWrap`, `DArc`/`DLArc`, `DeliverCode`, static `BINDER_SHRINKER`, exported `rust_binder_fops`, and binderfs hooks like `rust_binder_open/ioctl/mmap/poll/flush`.
- Dependencies: pulls together all Rust submodules plus C binderfs bindings and kernel file/mm interfaces.
- Integration role: this is the top-level glue between kernel module load, binderfs device operations, and the deeper `Process`/`Thread`/`Context` implementation.
- Risks: C entrypoints rely on correct `private_data` ownership and `Arc::into_foreign/from_foreign` pairing. `RUST_BINDER_LAYOUT` is a hard ABI contract with C. `DeliverToRead` is the central work-queue polymorphism point, so list-safety invariants matter broadly.
- Study notes: start with `BinderReturnWriter` and `DeliverToRead`, then inspect the file-op wrappers, then the seq_file dump helpers. `ptr_align` and `DeliverCode` are small but reused support pieces.
