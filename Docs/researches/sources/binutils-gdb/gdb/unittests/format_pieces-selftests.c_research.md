# Research: sources/binutils-gdb/gdb/unittests/format_pieces-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/format_pieces-selftests.c`
- Purpose: validates parsing of format strings into `format_pieces`, including escape handling, standard printf specifiers, GDB-specific `%p...` extensions, integer size modifiers, and Windows `%I64`.
- Important symbols: `expected_format_piece`, `check`, `argclass`, `literal_piece`, `int_arg`, `long_arg`, `long_long_arg`, `size_t_arg`, `ptrdiff_t_arg`, `USE_PRINTF_I64`.
- Dependencies: `gdbsupport/format.h`, `gdbsupport/selftest.h`, compile-time `USE_PRINTF_I64` choosing `"I64"` vs `"ll"`.
- Integration role: protects the parser that classifies format arguments and counts integer width arguments (`n_int_args` for `*.*` patterns).
- Risks/study notes: output comparison uses `piece_str` slices, so failures likely indicate tokenization/classification bugs rather than rendering issues; GDB-format parsing is explicitly gated by `gdb_format=true`.
