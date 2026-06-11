# Research: sources/bpf-next/rust/kernel/iov.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/iov.rs`
- Purpose: typed wrappers for `struct iov_iter` as source or destination streams, supporting copy helpers and simple buffered read semantics.
- Important symbols: `IovIterSource<'data>`, `IovIterDest<'data>`; `from_raw`, `len`, `advance`, `revert`, `copy_from_iter[_vec/_raw]`, `copy_to_iter`, `simple_read_from_buffer`.
- Dependencies/integration: uses raw `iov_iter` layout and C helpers like `_copy_from_iter`, `_copy_to_iter`, `iov_iter_advance/revert`; integrates with kernel allocators for vector growth.
- Risks/study notes: direction is runtime-asserted against `data_source`; both types are intentionally non-`Send` by lifetime/PhantomData modeling; `copy_from_iter_raw` relies on the C API guarantee that it never writes uninitialized bytes.
