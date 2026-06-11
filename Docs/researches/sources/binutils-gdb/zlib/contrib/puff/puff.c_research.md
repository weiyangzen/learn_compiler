# Research: sources/binutils-gdb/zlib/contrib/puff/puff.c

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/puff/puff.c`
- Purpose: compact reference-quality DEFLATE inflater emphasizing clarity and small size over speed, with a scanning mode to compute output size without emitting bytes.
- Important symbols: `struct state` tracks bit/input/output state plus `jmp_buf`; core helpers are `bits()`, `stored()`, `decode()`, `construct()`, `codes()`, `fixed()`, `dynamic()`, and exported `puff()`.
- Algorithm notes: builds canonical Huffman decode tables from code lengths; supports stored, fixed-Huffman, and dynamic-Huffman blocks; `setjmp`/`longjmp` handle out-of-input during bit decoding without deeply threading error returns.
- Dependencies/config: only includes `<setjmp.h>` and `puff.h`; `SLOW` selects the simpler decoder; `INFLATE_ALLOW_INVALID_DISTANCE_TOOFAR_ARRR` changes invalid-distance handling to synthesize zeros instead of erroring.
- Integration role: standalone educational/reference inflater and minimal bootstrap alternative to full zlib `inflate()`, paired with `pufftest.c`.
- Risks: `fixed()` uses static one-time table initialization and is explicitly not thread-safe; error handling depends on non-local jumps; output-buffer exhaustion returns positive status without partial retry support beyond restarting from the beginning.
- Study notes: comments are effectively format documentation for RFC 1951; `construct()`’s positive/negative return convention is central to understanding how incomplete versus oversubscribed Huffman sets are handled.
