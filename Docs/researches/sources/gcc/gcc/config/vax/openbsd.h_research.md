# Research: sources/gcc/gcc/config/vax/openbsd.h

## Purpose
This file adjusts the VAX target for OpenBSD by defining OS preprocessor builtins, source-language ABI types, and a restriction on named sections.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()` emits `__unix__`, `__OpenBSD__`, and matching builtin assertions.
- ABI type overrides: `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, and `WINT_TYPE`.
- `TARGET_HAVE_NAMED_SECTIONS false` disables named-section support for this configuration.

## Control flow
- The file contributes only macro overrides, so its effect is immediate at preprocessing and compile configuration time.
- Builtin generation affects front-end predefined macros.
- Type overrides affect language ABI decisions globally for OpenBSD/VAX builds.
- Disabling named sections constrains how backend section-selection logic can express output.

## Dependencies
- Layers on top of generic VAX target definitions.
- Depends on GCC builtin-definition helpers and target type-macro consumption in the front ends and middle end.
- Interacts indirectly with backend section logic by suppressing named-section capability.

## Integration points
- Front ends consume the builtin and type macros directly.
- Backend code that could otherwise rely on named sections must respect `TARGET_HAVE_NAMED_SECTIONS`.
- This header is usually paired with OpenBSD common target headers outside the listed set.

## Risks
- Type overrides are ABI-visible and can break compatibility with system headers if changed inconsistently.
- Disabling named sections may hide or constrain backend features that work on other ELF-like VAX targets.
- Since the file is purely declarative, regressions can be subtle and show up only in produced binaries or predefined macros.

## Test/build signals
- Build-time coverage comes from widespread use of the type macros and builtin hooks.
- Verification should include preprocessor macro dumps, ABI-sensitive type checks, and confirming section emission does not rely on named sections for OpenBSD/VAX builds.
