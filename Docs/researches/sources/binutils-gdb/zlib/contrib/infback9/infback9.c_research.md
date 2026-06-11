# Research: sources/binutils-gdb/zlib/contrib/infback9/infback9.c

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/infback9/infback9.c`
- Purpose: callback-based inflater for PKWare Deflate64 (“method 9”), analogous to `inflateBack()` but with a fixed 64K window.
- Important symbols: `inflateBack9Init_`, `inflateBack9`, `inflateBack9End`, helper macros for bit/input/output handling, optional `makefixed9()` when `MAKEFIXED` is defined.
- Dependencies: zlib internals `zutil.h`, `inflate9.h`, `inftree9.h`, generated `inffix9.h`, and caller-supplied `in_func`/`out_func`.
- Integration role: unsupported contrib decoder extending zlib with Deflate64 support without touching the normal inflate ABI.
- Risks/study notes: state machine and table logic are internal-quality code, not public API-grade stable. Error paths depend on macros and `goto inf_leave`; correctness hinges on `WSIZE=65536` and the generated fixed tables.
