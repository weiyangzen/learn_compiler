# Research: sources/gcc/gcc/testsuite/gcc.dg/setjmp-7.c

## Purpose
Exercises GCC handling of setjmp/longjmp state so optimization does not corrupt nonlocal control transfer, local liveness, or signal-driven recovery.

## Important APIs/Data Structures
Defined functions: foo. Named aggregates struct __jmp_buf_tag, struct globals. Relevant file-scope state includes struct __jmp_buf_tag { }; typedef struct __jmp_buf_tag jmp_buf[1]; struct globals { jmp_buf listingbuf; }; extern struct globals *const ptr_to_globals.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes 1 conditional checks.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target indirect_jumps } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The main regression risk is optimizer motion across setjmp state or longjmp edges, which can invalidate locals, saved masks, or recovery control flow.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -fno-guess-branch-probability -w`. Target-support filters or skip/xfail rules are active for this case.
