# Research: sources/bpf-next/drivers/gpu/nova-core/sbuffer.rs

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/sbuffer.rs`
Small abstraction for treating multiple discontiguous byte slices as one read/write stream. `SBufferIter` supports `new_reader`, `new_writer`, `read_exact`, `write_all`, `flush_into_kvec`, and iterator-style byte reads.

It integrates with GSP queue/message code to avoid requiring contiguous buffers up front. Risks are modest but real: it encodes short-read/short-write as `EINVAL`/`ETOOSMALL`, assumes non-empty slices after filtering, and `flush_into_kvec` eagerly copies all remaining data.
