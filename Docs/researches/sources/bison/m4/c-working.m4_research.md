# Research: sources/bison/m4/c-working.m4

- Purpose: Defines Autoconf helpers that sanity-check C compilation and verify whether the active language compiler works when `POSIXLY_CORRECT=1` is exported.
- Important APIs/data structures: `BISON_TEST_FOR_WORKING_C_COMPILER`, `BISON_CHECK_WITH_POSIXLY_CORRECT`, `BISON_LANG_COMPILER_POSIXLY_CORRECT`, `BISON_C_COMPILER_POSIXLY_CORRECT`; cache variable `bison_cv_[]_AC_LANG_ABBREV[]_supports_posixly_correct`; substitutions `BISON_C_WORKS` and `<LANG>_COMPILER_POSIXLY_CORRECT`.
- Control flow: `BISON_TEST_FOR_WORKING_C_COMPILER` tries a trivial compile using `CHAR_BIT`; `BISON_CHECK_WITH_POSIXLY_CORRECT` snapshots and restores the environment variable around arbitrary probe code; `BISON_LANG_COMPILER_POSIXLY_CORRECT` runs an `AC_LINK_IFELSE` under that environment and caches the result; the C wrapper pushes and pops `AC_LANG([C])`.
- Dependencies: Autoconf core macros, shell environment handling, `AWK`, and compiler driver variables like `_AC_CC` and `_AC_LANG_PREFIX`.
- Integration points: Consumed from `configure.ac`-style logic to gate build rules and to decide whether debug-flag probes are safe under POSIXly-correct environments.
- Risks: The environment-restore logic is subtle and depends on correctly distinguishing unset vs set-but-unexported vs exported `POSIXLY_CORRECT`; the macro also relies on Autoconf internal naming conventions such as `_AC_LANG_ABBREV`.
- Test/build signals: Failing the simple compile emits `AC_MSG_FAILURE`; successful probes materialize into cached `configure` results and substituted shell booleans used later by the build.
