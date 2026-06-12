# Research: sources/gcc/gcc/testsuite/gcc.dg/sso-4.c

## Purpose
Test support of scalar_storage_order attribute. Exercises scalar_storage_order attribute semantics, diagnostics, and layout-sensitive code generation.

## Important APIs/Data Structures
Defined functions: incompatible_assign. Named aggregates struct S; typedefs S1, S2, S3. Relevant file-scope state includes typedef struct S __attribute__((scalar_storage_order("big-endian"))) S1; typedef struct S __attribute__((scalar_storage_order("little-endian"))) S2; typedef struct S __attribute__((scalar_storage_order("other"))) S3.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Reverse storage-order support is brittle because type compatibility, address-taking rules, and byte layout all need to agree across passes.

## Test/Build Signals
dg-do expects `compile`. Observed test signals include `dg-error`.
