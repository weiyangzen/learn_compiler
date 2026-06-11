# Research: sources/bpf-next/rust/kernel/uaccess.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/uaccess.rs`
Purpose: safe incremental read/write API over userspace memory ranges. Important symbols: `UserPtr`, `UserSlice`, `UserSliceReader`, `UserSliceWriter`, typed `read<T: FromBytes>`/`write<T: AsBytes>`, partial/file-offset helpers, `strcpy_into_buf`, `write_dma`, and internal `raw_strncpy_from_user`; dependencies are user-copy bindings, allocator/vec support, `Coherent`, file offsets, and transmute traits. Integration role: canonical Rust interface for kernel/user memory transfer with TOCTOU-aware reader/writer progression and typed copies. Risks/study notes: safety is about well-defined failure/data-race behavior, not snapshot consistency; repeated `UserSlice::new` on the same address can reintroduce TOCTOU bugs; some APIs may partially modify destination/source-visible memory on error, matching kernel copy semantics.
