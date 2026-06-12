# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-builtins-pure.c

## Purpose
Verify that selected MSA builtins behave as pure operations in optimization, allowing a single load to feed multiple derived values.

## Important APIs/Data Structures
Type aliases: `double v2f64 __attribute__ ((vector_size (16)))`, `long long v2i64 __attribute__ ((vector_size (16)))`, `int v4i32 __attribute__ ((vector_size (16)))`.
Target builtins: `__builtin_msa_shf_w`, `__builtin_msa_fcun_d`.
Defined entry points/helpers: `foo`.

## Control Flow
There is one straight-line function: load a vector from `*a`, shuffle it, derive a compare result from the original and shuffled forms, and return one lane so DCE cannot discard the computation.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mfp64 -mhard-float -mmsa`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mfp64 -mhard-float -mmsa`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mfp64 -mhard-float -mmsa" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `ld`.
