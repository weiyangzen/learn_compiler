# Research: sources/bpf-next/fs/iomap/trace.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/iomap/trace.c`
Purpose: instantiates iomap tracepoints. Important symbols: `CREATE_TRACE_POINTS` and inclusion of `trace.h`. Dependencies/integration: build-time companion to `trace.h`; no runtime logic beyond tracepoint definition emission. Risks/study notes: trace ABI is explicitly unstable per header comments.
