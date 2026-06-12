# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-pr81231.c

## Purpose
This small compile-only regression test checks GCC's type compatibility handling for `__atomic_load_n` when the pointee type is an incomplete enum. It targets a front-end diagnostic corner case from PR 81231.

## Important APIs/Data Structures
- ``foo` calls `__atomic_load_n` with pointers to incomplete enum types.`
- `Two `dg-error` annotations require incompatible-type diagnostics.`

## Control Flow
The file declares incomplete enums and then uses them in builtin calls inside `foo`. The test passes only if both calls are rejected as incompatible.

## Dependencies
Important harness options: `dg-options "" `.

## Integration Points
It plugs into the same builtin type-checking path used for ordinary scalar atomic loads, but stresses incomplete-type handling rather than memory-model logic. The opening source comment frames the testcase as: PR c/81231.

## Risks
Incomplete-type rules are easy to regress when builtin typing is refactored. The file is also text-fragile because its oracle is an error message.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 2 expected error annotation(s).
