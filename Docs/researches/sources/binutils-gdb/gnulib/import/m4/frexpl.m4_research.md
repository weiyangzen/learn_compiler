# Research: sources/binutils-gdb/gnulib/import/m4/frexpl.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/frexpl.m4`
Purpose: long-double analogue of `frexp`, with declaration checks, libc/libm discovery, and correctness probes. Important outputs are `HAVE_DECL_FREXPL`, `HAVE_FREXPL`, `HAVE_FREXPL_IN_LIBC`, `REPLACE_FREXPL`, `FREXPL_LIBM`; dependencies include `gl_LONG_DOUBLE_VS_DOUBLE`, `gl_USE_SYSTEM_EXTENSIONS`, and `gl_FUNC_FREXP` when fallback can alias double semantics. Integration role: drives inclusion of `lib/frexpl.c` and its link requirements. Risks/study notes: the runtime probe encodes many historical long-double ABI bugs across Darwin/PowerPC, AIX, BeOS, IRIX, and MinGW; long-double format assumptions are central here.
