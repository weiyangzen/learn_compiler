# Research: sources/babeltrace/m4/ac_extensions.m4

Source group: `group-000006-fadfb45de6bf`
Grouped report: `Docs/researches/groups/group-000006-fadfb45de6bf_research.md`

## `sources/babeltrace/m4/ac_extensions.m4`
- Purpose: Autoconf macro backport/override for enabling platform-specific feature-test macros consistently across older Autoconf versions.
- Important symbols/configuration: `AC_USE_SYSTEM_EXTENSIONS` and `gl_USE_SYSTEM_EXTENSIONS`; `AH_VERBATIM([USE_SYSTEM_EXTENSIONS], ...)` emits feature macros like `_GNU_SOURCE`, `_DARWIN_C_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_XOPEN_SOURCE`, `__EXTENSIONS__`; compile-time cache checks decide whether `__EXTENSIONS__` and `_XOPEN_SOURCE=500` are safe/needed.
- Dependencies: Autoconf/M4 primitives (`AC_DEFUN_ONCE`, `AC_BEFORE`, `AC_CHECK_HEADER`, `AC_COMPILE_IFELSE`, `AC_DEFINE`, `AC_REQUIRE`).
- Integration role: Build-system compatibility shim. It centralizes libc/platform extension enablement before compile tests and generated config headers are produced.
- Risks: Feature-test macros change visible libc/API surfaces and can affect portability subtly. The comments note ordering hazards with `AC_COMPILE_IFELSE`/`AC_RUN_IFELSE`; misuse in `configure.ac` or gnulib dependency declarations can cause warnings or wrong probe environments.
- Study notes: This is copied/adapted infrastructure, not project-specific logic. The most relevant part is the strict “must be AC_REQUIRE’d early” rule.
