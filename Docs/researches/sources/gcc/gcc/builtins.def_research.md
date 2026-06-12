# Research: sources/gcc/gcc/builtins.def

## Purpose
`builtins.def` is GCC's central X-macro registry for builtin functions. It does not implement expansion itself; instead it defines a contract around `DEF_BUILTIN(...)` and then enumerates builtin families so other compilation units can instantiate enums, declaration tables, metadata records, or registration code by including this file with different macro definitions in scope.

## Important APIs/data structures
- The file-level API is the required include-time macro `DEF_BUILTIN (ENUM, NAME, CLASS, TYPE, LIBTYPE, BOTH_P, FALLBACK_P, NONANSI_P, ATTRS, IMPLICIT, COND)`.
- Convenience wrapper macros classify builtins before forwarding to `DEF_BUILTIN`, including `DEF_GCC_BUILTIN`, `DEF_SYNC_BUILTIN`, `DEF_LIB_BUILTIN`, `DEF_EXT_LIB_BUILTIN`, `DEF_C94_BUILTIN`, `DEF_C99_BUILTIN`, `DEF_C11_BUILTIN`, `DEF_C23_BUILTIN`, `DEF_C2Y_BUILTIN`, `DEF_C99_COMPL_BUILTIN`, `DEF_BUILTIN_STUB`, `DEF_COROUTINE_BUILTIN`, `DEF_GOACC_BUILTIN`, `DEF_GOMP_BUILTIN`, `DEF_TM_BUILTIN`, and `DEF_SANITIZER_BUILTIN`.
- Families for `_FloatN` and `_FloatNx` are generated with `DEF_GCC_FLOATN_NX_BUILTINS` and `DEF_EXT_LIB_FLOATN_NX_BUILTINS`, which derive multiple builtin entries from one type macro.
- Attribute helper macros such as `ATTR_MATHFN_ERRNO`, `ATTR_MATHFN_FPROUNDING`, and `ATTR_MATHFN_FPROUNDING_ERRNO` encode policy decisions based on global flags like `flag_errno_math`, `flag_rounding_math`, and `flag_non_call_exceptions`.
- The builtin inventory itself is the data structure: entries name an enum id, external spelling, builtin class, type id from `builtin-types.def`, library fallback type, exposure policy, attributes from `builtin-attrs.def`, and enablement conditions.

## Control flow
- Inclusion starts by expecting the includer to provide `DEF_BUILTIN`.
- This file layers semantic wrappers on top of that primitive so later entries can be written in a compact, category-specific form.
- It then emits a long ordered sequence of builtin definitions. The order is significant to consumers that generate enum values or parallel metadata arrays from repeated inclusion.
- Registration conditions are encoded declaratively in macro arguments. Examples include language standard gates (`!flag_isoc99`), runtime-library capability checks (`targetm.libc_has_function(...)`), target hooks (`targetm.floatn_builtin_p`, `targetm.emutls.get_address`), and feature flags (`flag_openmp`, `flag_openacc`, `flag_tm`, sanitizer masks, `flag_coroutines`).
- Near the end, it splices in additional registries via `#include "sync-builtins.def"`, `omp-builtins.def`, `gtm-builtins.def`, `sanitizer.def`, and `coroutine-builtins.def`, then tears down with `#undef DEF_BUILTIN`.

## Dependencies
- Type identifiers referenced by `TYPE` and `LIBTYPE` come from `builtin-types.def`.
- Attribute list ids such as `ATTR_CONST_NOTHROW_LEAF_LIST` come from `builtin-attrs.def`.
- Many enablement predicates depend on global frontend/driver flags and target hooks declared elsewhere, especially `targetm.*`, `flag_isoc*`, `flag_openmp`, `flag_openacc`, `flag_tm`, `flag_sanitize`, `flag_errno_math`, `flag_rounding_math`, and `flag_non_call_exceptions`.
- The included subsidiary definition files extend the master registry for synchronization, OpenMP/OpenACC, GNU TM, sanitizers, and coroutines.

## Integration points
- Any GCC source file that needs builtin metadata can include `builtins.def` with a custom `DEF_BUILTIN` to synthesize enums, declaration descriptors, name tables, or registration routines.
- `builtins.h` is the public companion for builtin expansion/lookup APIs; this file is the declarative source those APIs ultimately depend on.
- The target hook conditions here connect builtin availability to backend capabilities and libc feature probing.
- Language front ends rely on the `BOTH_P`, `NONANSI_P`, `IMPLICIT`, and `COND` fields to decide whether ordinary library names, `__builtin_` names, and implicit creation are legal in a given mode.

## Risks
- This file is highly order-sensitive because it is consumed as an X-macro list; inserting, deleting, or reordering entries can silently desynchronize generated enums and tables if consumers assume a stable sequence.
- The wrapper macros hide a large semantic surface. A wrong choice between `DEF_LIB_BUILTIN`, `DEF_EXT_LIB_BUILTIN`, `DEF_C99_BUILTIN`, or a stub changes fallback behavior, conformance exposure, and implicit generation rules.
- Enablement expressions depend on global flags and target hooks, so mistakes may only appear under specific standards modes, sanitizers, offloading modes, or targets.
- Attribute macro selection is optimization-significant. Misclassifying a builtin as `const`/`pure`/nothrow can cause miscompilation rather than just diagnostics drift.

## Test/build signals
- There is no executable logic in this file by itself; confidence comes from successful compilation of all includers that instantiate it with different `DEF_BUILTIN` expansions.
- Because the registry covers standard library names, target-specific builtins, sanitizer/offload families, and floating-type variants, regressions usually surface as enum mismatches, missing builtin declarations, incorrect folding/expansion, or target-configuration build failures.
- The presence of feature-gated entries and nested included registries is a signal that broad matrix testing across language standards and targets is important after edits.
