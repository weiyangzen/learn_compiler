# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-ps-7.c

## Purpose
Repeat the vectorization/code-generation check from `mips-ps-5.c` for the `-mgp32` ABI configuration.

## Important APIs/Data Structures
Defined entry points/helpers: `foo`.
Global state or fixtures: `a`, `b`, `c`.
External integration symbols: `aligned`.

## Control Flow
A counted loop assigns each `a[i]` using a compare-plus-select expression. The test depends on vectorization and if-conversion turning that scalar loop into paired-single instructions.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mgp32 -mpaired-single -ftree-vectorize forbid_cpu=octeon.*`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mgp32 -mpaired-single -ftree-vectorize forbid_cpu=octeon.*`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mgp32 -mpaired-single -ftree-vectorize forbid_cpu=octeon.*" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tadd\\.ps\t`, `\tc\\.eq\\.ps\t`, `\tmov\[tf\]\\.ps\t`.
