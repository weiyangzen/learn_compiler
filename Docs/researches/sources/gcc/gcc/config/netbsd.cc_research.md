# Research: sources/gcc/gcc/config/netbsd.cc

## Purpose
This file patches selected GCC builtin function assembler names for NetBSD so they bind to libc’s `__c99_*` entry points instead of the unprefixed names.

## Important APIs/data structures
- `netbsd_patch_builtin(enum built_in_function fncode)`: finds explicit and implicit builtin declarations, constructs a new assembler name, and applies it.
- `netbsd_patch_builtins()`: patches `BUILT_IN_CABSF`, `BUILT_IN_CABS`, and `BUILT_IN_CABSL`.
- Uses GCC tree APIs such as `builtin_decl_explicit`, `builtin_decl_implicit`, `DECL_ASSEMBLER_NAME`, `IDENTIFIER_POINTER`, and `set_user_assembler_name`.

## Control flow
`netbsd_patch_builtins()` calls the helper for each targeted complex-absolute builtin. The helper exits early if the builtin is absent, otherwise rewrites the assembler name for both explicit and implicit declarations if present.

## Dependencies
- GCC tree and varasm infrastructure: `tree.h`, `varasm.h`.
- Prototype exposure through `netbsd-protos.h`.
- `ACONCAT` from GCC system support.

## Integration points
- Invoked from `netbsd.h` via `SUBTARGET_INIT_BUILTINS`.
- Affects code generation and symbol binding for builtin complex-absolute functions on NetBSD.

## Risks
- Hard-coded knowledge of `__c99_` symbol naming can become stale if libc conventions change.
- The patch list is selective; missing related builtins could lead to inconsistent symbol resolution.
- Symbol rewriting at builtin-init time is subtle and easy to miss during target maintenance.

## Test/build signals
- Best validated with assembly or symbol-reference tests that confirm calls go to `__c99_cabsf`, `__c99_cabs`, and `__c99_cabsl`.
- Successful NetBSD target initialization is required for the hook to execute.

