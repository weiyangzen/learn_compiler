# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/pr84220-xxperm.c

## Purpose
This file is a compile-only regression test under `gcc.target/powerpc` for PR-specific PowerPC backend behavior. The leading comments frame the scenario as PR target/84220. It is intended to compile successfully without exposing an internal compiler error or target-specific miscompile. The test is centered on AltiVec/VSX vector semantics and target-specific builtin lowering.

## Important apis/data structures
File-scope state: `vdz`, `vsllz`, `vullz`, `vfz`, `vsiz`, `vuiz`, `vssz`, `vusz`. Target-sensitive builtins/intrinsics: `vec_xxpermdi`. Headers in use: `#include <altivec.h>`.

## Control flow
Failure paths terminate via abort, so correctness is encoded as reaching the end of the test without trapping.

## Dependencies
Direct header dependencies are `#include <altivec.h>`. Semantic dependence on target builtins/intrinsics is central, especially `vec_xxpermdi`.

## Integration points
The file integrates with the GCC testsuite through DejaGnu `dg-*` directives that choose compile vs run mode, target filters, and pass/fail checks.

## Risks
Vector intrinsic coverage is architecture-level and may change when builtin overload resolution or ISA-specific lowering rules are adjusted.

## Test/build signals
Observed pass/fail signals come from successful compilation or from completing the runtime harness without aborting.
