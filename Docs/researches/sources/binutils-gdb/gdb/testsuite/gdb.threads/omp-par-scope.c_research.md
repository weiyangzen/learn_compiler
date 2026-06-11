# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/omp-par-scope.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/omp-par-scope.c`
Purpose: OpenMP lexical-scope visibility test across parallel, nested lexical, nested function, and nested parallel regions. Important symbols: locks `lock`/`lock2`, `omp_set_lock_in_order`, `single_scope`, `multi_scope`, optional `nested_func`, `nested_parallel`, `file_scope_var`; dependency `omp.h`. Integration role: carefully orders thread execution so GDB can inspect shared/private/firstprivate variables at reproducible points. Risk: OpenMP runtime/compiler support and GNU nested-function support are configuration-sensitive.
