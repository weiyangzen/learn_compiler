# Research: sources/binutils-gdb/zlib/inffast.c

Source group: `group-000672-af164769aa4d`
Grouped report: `Docs/researches/groups/group-000672-af164769aa4d_research.md`

## `sources/binutils-gdb/zlib/inffast.c`
- Purpose: hot-path decoder for literal/length/distance processing when inflate has enough input and output to avoid frequent boundary checks. The single symbol `inflate_fast()` works with local copies of stream/state fields and handles both direct-output and sliding-window match copies.
- Dependencies/integration: internal-only code included via `inffast.h`, driven by `inflate.c` and `infback.c`, and parameterized by compile-time flags like `ASMINF`, `INFLATE_STRICT`, and optional invalid-distance allowances. Risks/study notes: highly performance-tuned pointer arithmetic makes it sensitive to invariants (`avail_in >= 6`, `avail_out >= 258`, `bits < 8`); any state contract breakage here becomes decompression corruption or bounds bugs.
