# Research: sources/binutils-gdb/libiberty/acinclude.m4

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/acinclude.m4`
- Purpose: local Autoconf macro definitions for libiberty feature probes and fallback selection.
- Important macros:
  - `libiberty_AC_FUNC_STRNCMP`: runtime-tests whether `strncmp` overreads; if broken, adds replacement object via `AC_LIBOBJ([strncmp])`.
  - `libiberty_AC_DECLARE_ERRNO`: checks whether `errno` still needs an explicit declaration even with `<errno.h>`, defining `NEED_DECLARATION_ERRNO`.
  - `libiberty_NEED_DECLARATION(func)`: generic undeclared-function probe; emits `NEED_DECLARATION_<FUNC>`.
  - `libiberty_AC_FUNC_C_ALLOCA`: computes `CRAY_STACKSEG_END` and `STACK_DIRECTION` metadata needed by `alloca.c`.
- Dependencies/configuration: relies on Autoconf cache/probe machinery and `GCC_AC_FUNC_MMAP`; runtime probes include `mmap`, `/dev/zero`, and stack-growth tests.
- Integration role: drives whether libiberty compiles compatibility sources and what preprocessor constants end up in generated `config.h`.
- Risks:
  - `AC_TRY_RUN` probes degrade under cross-compilation; `strncmp` defaults to “working” and stack direction defaults to `0`.
  - `strncmp` probe assumes `mmap`/`/dev/zero` behavior that may vary by host.
- Study notes: this file explains why some fallback C sources exist even when libc nominally provides the function.
