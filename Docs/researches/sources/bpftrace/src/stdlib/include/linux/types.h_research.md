# Research: sources/bpftrace/src/stdlib/include/linux/types.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/include/linux/types.h`
Purpose: core vendored Linux type header. Important symbols: inclusion of `<asm/types.h>` and `<linux/posix_types.h>`, optional `__s128/__u128`, bitwise-endian tagged types (`__le16`, `__be32`, etc.), checksum types, `__aligned_*64`, and `__poll_t`. Dependencies: architecture `asm/types.h`, compiler support for `__int128`, and optional sparse `__CHECKER__`. Integration role: foundational type layer for nearly every other vendored Linux header and BPF stdlib C source. Risks/study notes: the `#warning` path shows these are kernel headers being repackaged for user-side compilation; alignment typedefs exist specifically to preserve 32/64-bit ABI compatibility.
