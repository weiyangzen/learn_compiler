# Research: sources/bpf-next/arch/arm64/lib/strlen.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/strlen.S`
High-performance `strlen` using 16-byte early check, then 32-byte loop with fast ASCII-friendly NUL detection and fallback to accurate detection for non-ASCII bytes. It includes a page-crossing slow path and tight interaction with MTE/KASAN granule safety via `MIN_PAGE_SIZE`. Integration is standard libc-like infrastructure; main study point is how safety constraints shape the initial access strategy.
