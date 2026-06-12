# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/udr-3.c

## Purpose
This GCC testsuite file is a compile-time OpenMP diagnostic regression for `declare reduction` handling. It feeds carefully chosen directive forms into the front end and anchors expected parser or semantic failures with inline diagnostics so later OpenMP changes cannot silently relax or misplace them.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-fopenmp -std=gnu89". `dg-error` appears 10 time(s): dg-error "one of the initializer call arguments should be"; dg-error "redeclaration of"; dg-error "redeclaration of"; plus 7 more.
- OpenMP or transform trigger syntax: `#pragma omp declare reduction (+: struct S: omp_out.s += omp_in.s)`; `#pragma omp declare reduction (*: struct S: omp_out.s *= omp_in.s) \`; `#pragma omp declare reduction (foo: struct S: omp_out.s += omp_in.s)`; `#pragma omp declare reduction (+: struct T: omp_out.t += omp_in.t)`; plus 21 more pragma sites.
- Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `struct S { int s; };`; `struct T { int t; };`; `struct U { int u; };`; `void bar (struct S *);`; `};`; `int a;`; plus 1 more.

## Control Flow
1. `f1` is a carrier for no explicit loop. The body carries `#pragma omp declare reduction (+: struct T: omp_out.t += omp_in.t)`; `#pragma omp parallel reduction (+: t) reduction (foo: s) reduction (*: s2)`; `#pragma omp parallel reduction (+: s)`.
2. `f2` is a carrier for no explicit loop. The body carries `#pragma omp declare reduction (foo: struct S: omp_out.s += omp_in.s) initializer (bar (&omp_priv))`; `#pragma omp declare reduction (bar: struct S: omp_out.s += omp_in.s) initializer (bar (&omp_orig)) /* { dg-error "one of the initializer call arguments should be" } */`.
3. `f3` is a carrier for no explicit loop. The body carries `#pragma omp declare reduction (f3: struct U: omp_out.u *= omp_in.u) /* { dg-note "'#pragma omp declare reduction' previously declared here" } */`; `#pragma omp declare reduction (f3: struct U: omp_out.u += omp_in.u) /* { dg-error "redeclaration of" } */`.
4. `f4` is a carrier for no explicit loop. The body carries `#pragma omp declare reduction (f4: long: omp_out += omp_in) /* { dg-note "'#pragma omp declare reduction' previously declared here" } */`; `#pragma omp declare reduction (f4: long int: omp_out += omp_in) /* { dg-error "redeclaration of" } */`; `#pragma omp declare reduction (f4: short unsigned: omp_out += omp_in)`.
5. `f5` is a carrier for no explicit loop. The body carries `#pragma omp declare reduction (+: struct S: omp_out.s += omp_in.s) initializer (omp_priv) /* { dg-error "expected" } */`; `#pragma omp declare reduction (+: struct T: omp_out.t += omp_in.t) initializer (omp_priv ()) /* { dg-error "expected" } */`.
6. There is no meaningful runtime path to execute; success is defined by diagnostics landing on the annotated lines during compilation.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- Compiler flag signal: dg-options "-fopenmp -std=gnu89".
- The primary pass/fail signal is diagnostic matching on annotated lines, so line numbers and statement adjacency are part of the oracle.
