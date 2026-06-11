# Research: sources/bpf-next/fs/iomap/trace.h

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/iomap/trace.h`
Purpose: defines iomap trace events for iteration, readpage/readahead, range operations, ioend addition, and direct-I/O begin/complete. Important symbols/configuration: event classes `iomap_readpage_class`, `iomap_range_class`, `iomap_class`; events like `iomap_iter`, `iomap_add_to_ioend`, `iomap_dio_rw_begin`, `iomap_dio_complete`; string tables for iomap and DIO flags/types. Dependencies/integration: relies on tracepoint infrastructure, inode/block metadata, and `TRACE_IOCB_STRINGS`. Risks/study notes: useful for reconstructing iterator and DIO state transitions; comments explicitly say these tracepoints are not stable kernel ABI.
