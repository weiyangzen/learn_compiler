# Research: sources/bpf-next/include/linux/iov_iter.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/iov_iter.h`
- Purpose: inline iteration engine over `struct iov_iter` storage variants.
- Important symbols/config: per-backend handlers `iterate_ubuf`, `iterate_iovec`, `iterate_kvec`, `iterate_bvec`, `iterate_folioq`, `iterate_xarray`, `iterate_discard`; generic frontends `iterate_and_advance2`, `iterate_and_advance`, and `iterate_and_advance_kernel`; callback types `iov_step_f` and `iov_ustep_f`.
- Dependencies/integration/risks/study notes: depends on `uio`, `bvec`, and folio queue abstractions. Integration role is generic buffered/direct I/O plumbing that needs to walk heterogeneous iterator backends while updating offsets/counts consistently. Risks: callbacks return “remaining bytes”, not consumed bytes; UBUF/IOVEC paths may fault; kernel-only helper explicitly excludes user-backed iterators.
