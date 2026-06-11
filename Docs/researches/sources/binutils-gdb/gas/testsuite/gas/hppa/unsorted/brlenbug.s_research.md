# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/brlenbug.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/brlenbug.s`
Large HPPA regression input centered on `regex_compile`, plus exported data `re_syntax_options`, `re_error_msg`, `re_max_failures`, and a 256-byte `re_syntax_table`. Visible dependencies are heavy: `malloc/realloc/free/memset/strcmp`, ctype tables, and helper routines like `store_op1`, `insert_op2`, `compile_range`, and `group_in_compile_stack`; integration-wise this stresses GAS on real compiler output with PIC relocations, dense local labels, computed switch branches, and repeated fragment growth. Main risks are layout sensitivity, branch/fragment-length handling, and the fact this is only a partial view of a much larger compiled routine; study it by tracking the prologue, the realloc/error-exit pattern ending at `L$0867`, and the character-class parsing block around `L$C0016`..`L$C0027`.
