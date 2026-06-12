# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/pr84220-sldw.c

## Purpose
This file is a compile-only regression test under `gcc.target/powerpc` for PR-specific PowerPC backend behavior. The leading comments frame the scenario as PR target/84220. It is intended to compile successfully without exposing an internal compiler error or target-specific miscompile. The test is centered on AltiVec/VSX vector semantics and target-specific builtin lowering.

## Important apis/data structures
Types/data structures: `vbc_t`, `vsc_t`, `vuc_t`, `vbi_t`, `vsi_t`, `vui_t`. File-scope state: `vbc_t`, `vsc_t`, `vuc_t`, `vbi_t`, `vsi_t`, `vui_t`, `vp_t`, `vbs_t`. Target-sensitive builtins/intrinsics: `vec_sldw`. Headers in use: `#include <altivec.h>`.

## Control flow
The relevant control flow is compile-time only: parsing and lowering must reach the annotated invalid call sites and emit diagnostics.

## Dependencies
Direct header dependencies are `#include <altivec.h>`. Semantic dependence on target builtins/intrinsics is central, especially `vec_sldw`.

## Integration points
The file integrates with the GCC testsuite through DejaGnu `dg-*` directives that choose compile vs run mode, target filters, and pass/fail checks.

## Risks
Vector intrinsic coverage is architecture-level and may change when builtin overload resolution or ISA-specific lowering rules are adjusted.

## Test/build signals
Observed pass/fail signals come from successful compilation or from completing the runtime harness without aborting.
