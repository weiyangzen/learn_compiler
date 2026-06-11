# Research: sources/bpf-next/fs/ext2/trace.h

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext2/trace.h`
- Purpose and integration: declares ext2 direct-I/O trace events for observability around read/write begin/end and write endio completion.
- Important symbols/config: `DECLARE_EVENT_CLASS(ext2_dio_class)` captures device, inode, size, offset, request length, `ki_flags`, async/sync mode, and return value; `DEFINE_DIO_RW_EVENT(...)` expands concrete events; `TRACE_EVENT(ext2_dio_write_endio)` covers completion with a distinct payload.
- Risks and study notes: this is ABI-like for tracing userspace tools, so field names and printed semantics matter. It depends on `struct kiocb`, `struct iov_iter`, VFS helpers like `file_inode()`, and tracepoint infrastructure.
