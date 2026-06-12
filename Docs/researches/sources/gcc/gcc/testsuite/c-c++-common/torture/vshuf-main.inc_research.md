# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-main.inc

## Purpose
- Shared driver fragment for `__builtin_shuffle` torture tests. It supplies the standalone `main` routine that walks single-vector and dual-vector shuffle tables populated by the typed `vshuf-v*.c` instantiations and their `vshuf-*.inc` data fragments.

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: builtins __builtin_shuffle, __builtin_memcmp.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: none beyond the default testsuite runtime and compiler front end.

## Integration points
- `Include graph`: reused by sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v16hi.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v16qi.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v2df.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v2di.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v2sf.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v2si.c, and 8 more, so edits here fan out across multiple translation units in this work item.
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- Torture cases integrate with GCC's code generation pipeline by keeping the test logic small but ABI-sensitive, so they stress lowering rather than a large harness.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.

## Test/build signals
- `Mode`: `dg-do unspecified` with 27 source line(s) in this file.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
