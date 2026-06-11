# Research: sources/binutils-gdb/gas/acinclude.m4

Source group: `group-000170-3dd9ee4e9060`
Grouped report: `Docs/researches/groups/group-000170-3dd9ee4e9060_research.md`

## `sources/binutils-gdb/gas/acinclude.m4`
Local Autoconf macro library for gas. It defines reusable feature tests and shell-list utilities that can be invoked from `configure.ac` or related M4 inputs.

Important symbols/configuration:
- `GAS_CHECK_DECL_NEEDED(name, typedefname, typedef, headers)`:
  - link-tests whether a declaration is needed and emits `NEED_DECLARATION_<NAME>` if missing.
- `GAS_WORKING_ASSERT`:
  - link-tests for broken `assert` macro behavior and defines `BROKEN_ASSERT` if necessary.
- `GAS_UNIQ(listvar)`:
  - shell snippet that deduplicates whitespace-separated lists in-place.
- `GAS_HAVE_TIME_TYPE_MEMBER(type, member)`:
  - compile-tests `time.h` struct member presence and defines `HAVE_<MEMBER>`.
- `GAS_HAVE_SYS_STAT_TYPE_MEMBER(type, member1, member2)`:
  - compile-tests nested `sys/stat.h` member presence and defines `HAVE_<MEMBER1>_<MEMBER2>`.

Dependencies/integration:
- Uses standard Autoconf primitives: `AC_DEFUN`, `AC_MSG_CHECKING`, `AC_CACHE_VAL`, `AC_LINK_IFELSE`, `AC_COMPILE_IFELSE`, `AC_DEFINE`.
- Intended to be included during configure generation; these macros do not run directly.
- Generated defines feed C compilation through `confdefs.h`/`config.h`.

Risks:
- Cache variable names are macro-generated and simple; careless reuse with colliding names could be confusing.
- The member-detection macros force `_BSD_SOURCE 1`, which is a portability tactic visible here but may interact with system headers differently across platforms.
- `GAS_UNIQ` is shell-text expansion, so quoting/whitespace assumptions matter if reused with atypical list contents.

Study notes:
- This file is the closest thing here to gas-specific configure logic, unlike the heavily generic generated `configure` scripts.
- The macros show what kinds of portability issues gas expects: missing declarations, broken assertions, and slight libc/struct layout variation.
