# Research: sources/binutils-gdb/zlib/contrib/puff/pufftest.c

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/puff/pufftest.c`
- Purpose: command-line example/test driver for `puff()`, including scan-only, write-output, skip-header, and deliberate short-output coverage modes.
- Important symbols: `bythirds()` growth heuristic for input buffer reallocations, `load()` file/stdin reader, `main()` argument parser handling `-w`, `-f`, and numeric skip offsets.
- Dependencies/config: uses stdio/stdlib and `puff.h`; on DOS/OS2/Windows/Cygwin it switches stdout to binary mode via `SET_BINARY_MODE`.
- Integration role: practical demonstration of the two-pass `puff()` usage pattern: first call with `NIL` to learn decompressed size, second call with allocated output to emit bytes.
- Risks: if `-f` is used, the second call intentionally truncates output space and ignores the second `puff()` return code; `load()` treats empty input and I/O failure the same (`len == 0`).
- Study notes: the two-pass pattern is the clearest consumer example for `puff()`’s API contract and error codes.
