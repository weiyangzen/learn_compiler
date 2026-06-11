# Research: sources/bpf-next/arch/arc/lib/strlen.S

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/lib/strlen.S`
Purpose: optimized `strlen` that probes initial misalignment, then scans two words per loop for zero bytes. Important symbols are `ENTRY_CFI(strlen)`, `.Loop`, `.Lend`, and `.Learly_end`; the code uses `0x01010101`, rotated masks, and `norm` to locate the first zero byte. Dependencies are ARC endianness branches and cache-line-friendly aligned loads; integration role is the architecture `strlen` primitive. Risk/study note: the early prologue is denser than the main loop because it handles arbitrary starting alignment, so that portion is the main area to study for off-by-one mistakes.
