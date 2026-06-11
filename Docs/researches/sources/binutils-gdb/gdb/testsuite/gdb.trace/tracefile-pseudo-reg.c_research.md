# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/tracefile-pseudo-reg.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/tracefile-pseudo-reg.c`
Purpose: tracefile target for pseudo-register/target-description handling on x86_64 AVX state. Important symbols: `register __v8si a asm("xmm15")`, inline asm label `traceme`, `dummy`, `end`. Dependencies/role: `<immintrin.h>` and named register binding ensure a known SIMD register carries test data at the traced call site. Risks/study notes: comment notes compatibility compromise between `ymm15` semantics and older GCC register-name support.
