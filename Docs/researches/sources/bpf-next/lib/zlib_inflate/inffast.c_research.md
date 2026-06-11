# Research: sources/bpf-next/lib/zlib_inflate/inffast.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/inffast.c`
- Hot-path decoder for literal/length/distance expansion when enough input/output is available; optimized to handle most inflate runtime.
- Important symbols are `inflate_fast()` and the local unaligned 16-bit helper; it depends on `inflate.h`, `inftrees.h`, and window/table state prepared by `inflate.c`.
- Risks are in copy semantics and buffer assumptions: the entry preconditions (`avail_in >= 6`, `avail_out >= 258`, `state->bits < 8`) must hold, and the direct/window copy code has architecture-sensitive alignment and overlap optimizations.
