# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-4.inc

## Purpose
- Data fragment for the `4`-lane `__builtin_shuffle` torture family. It defines expected input, mask, and output tables that typed wrapper translation units consume to verify both one-input and two-input shuffle lowering.

## Important APIs/data structures
- `Functions`: no local function bodies; the file acts as a data/header fragment or a directive-only wrapper.
- `Types/data`: tagged types: S, S2.

## Control flow
- No standalone runtime control flow is defined here; the file primarily contributes declarations, tables, or compile-time directives.
- The real execution path is reached when scoped dependents include this file, notably sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v4df.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v4di.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v4hi.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v4sf.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v4si.c.

## Dependencies
- `Direct dependencies`: none beyond the default testsuite runtime and compiler front end.

## Integration points
- `Include graph`: reused by sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v4df.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v4di.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v4hi.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v4sf.c, sources/gcc/gcc/testsuite/c-c++-common/torture/vshuf-v4si.c, so edits here fan out across multiple translation units in this work item.
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- Torture cases integrate with GCC's code generation pipeline by keeping the test logic small but ABI-sensitive, so they stress lowering rather than a large harness.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.

## Test/build signals
- `Mode`: `dg-do unspecified` with 40 source line(s) in this file.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
