# Research: sources/gcc/config/visibility.m4

## Purpose
This file provides a configure probe for hidden symbol visibility support via GCC-style attributes. Its goal is to determine whether the target toolchain accepts `__attribute__((visibility("hidden")))` so GCC code can use visibility annotations conditionally.

## Important APIs/Data Structures
The sole exported macro is `GCC_CHECK_ATTRIBUTE_VISIBILITY`.
The probe caches its result in `gcc_cv_have_attribute_visibility`.
Temporary compiler state is carried by `save_CFLAGS` and a modified `CFLAGS` that appends `-Werror`.
Success emits `HAVE_ATTRIBUTE_VISIBILITY` through `AC_DEFINE`.

## Control Flow
The macro starts a cached check named “whether the target supports hidden visibility.” It saves the incoming `CFLAGS`, adds `-Werror`, and compiles a small program that declares a function with the hidden-visibility attribute.
If compilation succeeds under warning-as-error conditions, the cache variable becomes `yes`; otherwise it becomes `no`.
Finally, it restores `CFLAGS` and defines `HAVE_ATTRIBUTE_VISIBILITY` only when the cached result is positive.

## Dependencies
This file depends on `AC_DEFUN`, `AC_CACHE_CHECK`, `AC_COMPILE_IFELSE`, `AC_LANG_PROGRAM`, and `AC_DEFINE`.
It assumes the active C compiler understands GCC-style attributes if the target is to be considered supported.
The `-Werror` addition is a deliberate dependency on strict diagnostic behavior so that ignored or partially supported attributes do not slip through as false positives.

## Integration Points
The generated `HAVE_ATTRIBUTE_VISIBILITY` symbol is a configure-to-source handoff for code that wants to annotate declarations with hidden/default visibility only when safe.
This matters for shared-library symbol export control, plugin boundaries, and reducing externally visible ABI surface.
Because the test is compile-only, it integrates at the language and assembler acceptance layer rather than at runtime behavior.

## Risks
The check proves syntax acceptance under the current compiler flags, but it does not verify that the produced object code enforces the intended ELF or platform visibility semantics.
Compilers that accept the attribute but ignore it semantically could still pass if they do not warn under `-Werror`.
The probe is also C-specific in this file, so projects relying on C++ visibility handling may need separate confirmation elsewhere.

## Test/Build Signals
The primary signal is the cache variable `gcc_cv_have_attribute_visibility`.
Successful detection defines `HAVE_ATTRIBUTE_VISIBILITY 1` in generated headers.
A failed compile under `-Werror` is treated as lack of usable support and prevents the define from being emitted.
