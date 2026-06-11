# Research: sources/binutils-gdb/zlib/contrib/masmx64/inffas8664.c

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/masmx64/inffas8664.c`
Purpose: C wrapper that prepares state for the AMD64 assembly `inflate_fast` decoder and writes results back into `z_stream`/`inflate_state`.

Important symbols/configuration:
- Defines `type_ar` / `struct inffast_ar`, the exact memory layout consumed by `inffas8664fnc`.
- `inflate_fast(strm, start)` exists only under `#ifdef ASMINF`.
- `PAD_AVAIL_IN`/`PAD_AVAIL_OUT` are 6/258 on amd64 or MSVC AMD64, else 5/257.
- Aligns `ar.in` on a half-`hold` boundary before calling assembly.
- Interprets `ar.status`: `1` => `TYPE`, `2/3/4` => `BAD` with specific `strm->msg`.

Dependencies:
- `zutil.h`, `inftrees.h`, `inflate.h`, `inffast.h`, and external asm function `inffas8664fnc`.

Integration role:
- ABI bridge between normal zlib inflate state and the x64 assembly inner loop.

Risks:
- `type_ar` field order and offsets must exactly match the assembly source.
- Manual availability padding and bit/hold reconstruction are easy to break during upstream refactors.
- Only compiled when `ASMINF` is enabled; this is a specialized replacement path.

Study notes:
- This file is the best place to understand the assembly contract without reading raw asm first.
- The wrapper deliberately preserves zlib’s documented `inflate_fast()` preconditions.
