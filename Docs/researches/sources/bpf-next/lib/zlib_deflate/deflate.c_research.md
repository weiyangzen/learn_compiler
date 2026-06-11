# Research: sources/bpf-next/lib/zlib_deflate/deflate.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_deflate/deflate.c`
- Core kernel deflate encoder: owns stream init/reset/end, zlib framing, LZ77 match finding, window refill/sliding, and per-level dispatch via `configuration_table[]` to `deflate_stored()`, `deflate_fast()`, or `deflate_slow()`.
- Important symbols are `deflate_workspace`, `zlib_deflateInit2()`, `zlib_deflate()`, `longest_match()`, `fill_window()`, and hash/window macros like `INSERT_STRING`; it depends on `linux/zutil.h`, `defutil.h`, and optionally DFLTCC hooks from `dfltcc_deflate.h`.
- Integration/risk notes: software and hardware paths share the same public API, with DFLTCC able to bypass checksuming and block generation; correctness is sensitive to overlayed workspace layout, window/hash invariants, flush state transitions, and bounds assumptions around `MAX_MATCH`, `MIN_LOOKAHEAD`, and `avail_out == 0` retry behavior.
