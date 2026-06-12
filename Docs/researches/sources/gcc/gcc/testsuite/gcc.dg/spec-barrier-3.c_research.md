# Research: sources/gcc/gcc/testsuite/gcc.dg/spec-barrier-3.c

## Purpose
__builtin_speculation_safe_value returns a value with the same type as its first argument.  There should be a warning if that isn't type-compatible with the use. Tests either speculation-barrier typing or driver specs processing, depending on the file, with the expected behavior encoded in dg directives.

## Important APIs/Data Structures
Defined functions: f. Key compiler/runtime entry points include __builtin_speculation_safe_value.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The fragile part is diagnostic stability: wording, suggestion choice, and warning-versus-error classification are all part of the contract.

## Test/Build Signals
dg-do expects `compile`. Key options: `-fpermissive -Wpedantic`. Observed test signals include `dg-warning`.
