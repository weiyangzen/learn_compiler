# Research: sources/autoconf/lib/autoconf/types.m4

## Purpose
This file provides Autoconf’s type-oriented feature detection. It covers type existence, replacement typedefs, integer-width discovery, size and alignment probing, structure-member checks, and several compatibility wrappers around old type-related macros.

## Important APIs/data structures
- `AC_CHECK_TYPE`, `_AC_CHECK_TYPE_NEW`, `_AC_CHECK_TYPE_OLD`, `AC_CHECK_TYPES`, and their helper predicates implement both modern and backward-compatible type existence checks.
- `AC_TYPE_*` families cover specific standard and quasi-standard types such as `getgroups` array element type, `intmax_t`, `uintptr_t`, `long double`, `long long`, `mbstate_t`, `uid_t`, `gid_t`, `pid_t`, `off_t`, and `mode_t`.
- `_AC_TYPE_INT`, `_AC_TYPE_UNSIGNED_INT`, and their shell helper bodies probe for exact-width integer typedefs and possible replacements.
- `AC_CHECK_SIZEOF` and `AC_CHECK_ALIGNOF` turn compile- or run-derived numeric results into `SIZEOF_*` and `ALIGNOF_*` defines.
- `AC_CHECK_MEMBER`, `AC_CHECK_MEMBERS`, `_AC_STRUCT_DIRENT`, `AC_STRUCT_TM`, and `AC_STRUCT_TIMEZONE` handle structure-member availability and related type-layout questions.
- Numerous `AU_DEFUN` wrappers preserve older macro names and historical defines.

## Control flow
The core type-existence path uses compile tests rather than grep-based header scanning. `_AC_CHECK_TYPE_NEW` compiles snippets that distinguish a real type from a variable or incomplete declaration, caches the result in `ac_cv_type_*`, and then executes caller actions or emits replacement typedefs. `AC_CHECK_TYPE` first decides whether to follow modern or legacy semantics by inspecting its argument shape.

Higher-level type macros build on that primitive. Some simply check for a standard typedef and define a fallback if absent. Others, such as `AC_TYPE_INTPTR_T`, `AC_TYPE_UINTPTR_T`, or exact-width integer probes, iterate through candidate underlying C types and use compile-time boolean expressions to confirm width and signedness before defining replacements.

The latter half of the file handles numeric and structural properties. `AC_CHECK_SIZEOF` and `AC_CHECK_ALIGNOF` cache integer results and emit preprocessor constants. `AC_CHECK_MEMBER` generates compile probes that accept either direct member access or, if necessary, a fallback parse strategy, and `AC_STRUCT_TIMEZONE` combines structure-member checks with declaration and link tests for `tzname`.

## Dependencies
- Strong dependence on generic compile/link/run infrastructure from Autoconf core, including `AC_LANG_PROGRAM`, `AC_LANG_BOOL_COMPILE_TRY`, `AC_RUN_IFELSE`, `_AC_CACHE_CHECK_INT`, and shell-function generation helpers.
- Some macros require sibling modules, such as `AC_HEADER_DIRENT`, `AC_TYPE_UID_T`, `AC_HEADER_SYS_WAIT`, or declaration-check support.
- External behavior depends on the active language compiler’s type system, standard headers, and runtime ability for probes that use `AC_RUN_IFELSE`.

## Integration points
- Generated `config.h` files consume many of the emitted defines, typedef fallbacks, and `HAVE_*` symbols.
- Downstream C/C++ sources rely on this file to normalize platform differences in types, widths, alignments, and structure members.
- Other Autoconf modules call into the generic type/member probes rather than reimplementing them.

## Risks
- Type detection is subtle: the file explicitly defends against false positives from variables, incomplete structs, and C++-specific edge cases, so simplifications can easily reintroduce old bugs.
- Some macros still preserve legacy semantics or legacy define names for compatibility, which increases cognitive load and can confuse callers about what is guaranteed.
- Exact-width integer and size/alignment probes rely on compile- or run-time assumptions that may behave differently on exotic compilers or under cross compilation.

## Test/build signals
- Positive signals include cached `ac_cv_type_*`, `ac_cv_member_*`, `ac_cv_sizeof_*`, and `ac_cv_alignof_*` values plus emitted `HAVE_*`, typedef, and numeric defines.
- Runtime-assisted probes such as some `long long` checks provide stronger validation when execution is available.
- Failures appear as missing standard typedefs, inability to identify replacement integer types of exact width, or compile/link errors against target headers and structures.
