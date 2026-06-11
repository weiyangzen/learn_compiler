# Research: sources/bpf-next/arch/arc/lib/strcpy-700.S

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/lib/strcpy-700.S`
Purpose: ARC700 `strcpy` optimized for aligned 4-byte and 8-byte copying with a byte tail loop on terminator detection. Key labels are `charloop`, `loop`, `loop_start`, and `r3z`; it uses word-at-a-time zero-byte detection with `0x01010101` and emits bytes until the final NUL. It depends on alignment checks, endian-specific extraction of the terminating byte, and ARC post-increment memory ops; integration role is the architecture implementation of `strcpy`. Risk/study note: read-ahead is intentionally limited by alignment strategy to avoid touching the wrong cache line, so any change to alignment handling is correctness-sensitive near page boundaries.
