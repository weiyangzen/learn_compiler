# Research: sources/binutils-gdb/zlib/contrib/amd64/amd64-match.S

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/amd64/amd64-match.S`
- Purpose: AMD64 hand-written implementation of zlib `longest_match()` plus a no-op `match_init`, optimized for deflate match finding.
- Important symbols: exported `longest_match`, `match_init`; hard-coded `MAX_MATCH=258`, `MIN_LOOKAHEAD`, stack slots, and `deflate_state` field offsets like `dsWMask`, `dsPrev`, `dsNiceMatch`.
- Dependencies: ABI assumes SysV AMD64 calling convention (`rdi` state, `rsi` curmatch) and exact `deflate_state` layout from `deflate.h`; optional SSE path is present but disabled with `#undef USE_SSE`.
- Integration role: drop-in accelerated replacement for the hot match-search path in deflate on 64-bit x86.
- Risks/study notes: highest risk is struct-layout drift; the file documents alternate offsets for XCode/macOS variants. Correctness depends on magic constants and exact match-window semantics, so any zlib state layout change can silently corrupt compression.
