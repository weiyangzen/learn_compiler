# Research: sources/binutils-gdb/zlib/contrib/blast/blast.c

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/blast/blast.c`
- Purpose: standalone decompressor for PKWare DCL/“explode”-style streams, exposed as `blast()`.
- Important symbols: `struct state`, `bits()`, `decode()`, `construct()`, `decomp()`, and public `blast()`. Huffman tables are built from compact repeat-encoded length tables.
- Dependencies: only standard C headers plus `blast.h`; test mode adds stdio-based `main()`.
- Integration role: self-contained contrib decoder with callback-based I/O, separate from normal zlib inflate paths.
- Risks/study notes: `decomp()` uses process-wide static tables guarded by `static int virgin`, which is not thread-safe. Control flow uses `setjmp`/`longjmp` for out-of-input handling. Error codes distinguish format errors, input exhaustion, and output callback failure.
