# Research: sources/binutils-gdb/zlib/examples/enough.c

Source group: `group-000671-fd87fca09634`
Grouped report: `Docs/researches/groups/group-000671-fd87fca09634_research.md`

## `sources/binutils-gdb/zlib/examples/enough.c`
- Purpose: analysis tool that enumerates valid complete prefix-code length distributions and computes the maximum inflate Huffman table size required by zlib’s two-level decoder.
- Important symbols/configuration: global `g` stores search parameters and memoization state; `map()` indexes the `(syms,left,len)` state space; `count()` counts reachable prefix-code constructions; `been_here()` prunes repeated `(syms,left,len,mem,rem)` states; `examine()` computes table memory usage; `enough()` reports maxima.
- Dependencies: libc only (`stdio`, `stdlib`, `string`, `stdarg`, `stdint`, `assert`); this is an offline reasoning program, not linked into the library.
- Integration role: documents and stress-tests assumptions behind inflate table sizing, especially the root-table/sub-table strategy used by zlib for literal/length and distance codes.
- Risks: search space and memory usage grow quickly with arguments; heavy reliance on assertions and overflow guards; `string_printf()` reuses a consumed `va_list` after reallocation, which is undefined behavior and can misformat output on some platforms.
- Study notes: the long top comment is essential; read it before the code. The most important conceptual bridge is how prefix-code population (`count`) is separated from inflate table-space accounting (`examine`).
