# Research: sources/binutils-gdb/opcodes/config.in

Source group: `group-000539-245140008ba6`
Grouped report: `Docs/researches/groups/group-000539-245140008ba6_research.md`

## `sources/binutils-gdb/opcodes/config.in`
Purpose: Autoconf `autoheader` template for the `opcodes` subtree. It defines the feature-test and package macros that `configure` will materialize into `config.h`.

Important symbols/configuration:
- Include-order guard: errors on glibc if `config.h` is not included before system headers; defines `__CONFIG_H__`.
- Feature toggles: `ENABLE_CHECKING`, `ENABLE_NLS`, `HAVE_ICONV`, `HAVE_SIGSETJMP`, header-presence macros, declaration macros, `STDC_HEADERS`.
- Package metadata placeholders: `PACKAGE`, `PACKAGE_VERSION`, `PACKAGE_BUGREPORT`, `VERSION`, etc.
- Platform extension macros intentionally `#undef`-prepared for later definition: `_ALL_SOURCE`, `_GNU_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_TANDEM_SOURCE`, `__EXTENSIONS__`, `_POSIX_SOURCE`, `_POSIX_1_SOURCE`, `_MINIX`.
- `LT_OBJDIR` supports libtool’s uninstalled library directory.

Dependencies:
- Produced from `configure.ac` by `autoheader`; consumed by generated `config.h`.
- Affects compilation behavior across libc/platform variants rather than linking directly to source modules.

Integration role:
- Establishes compile-time portability contract for libopcodes sources like `cgen-opc.c`.
- Ensures headers, declarations, and extension namespaces are configured consistently before system includes.

Risks:
- This is only a template; direct inclusion without `configure` substitution would leave all probes undefined.
- Extension-macro ordering matters: projects including system headers before `config.h` can break portability or trigger the explicit glibc error.
- Behavior differences can be substantial when macros like `_GNU_SOURCE` or `ENABLE_CHECKING` are toggled by the build system.

Study notes:
- The file is declarative, not executable logic; the interesting part is which portability assumptions opcodes code may rely on after configuration.
- The explicit glibc guard indicates this project treats include order as a hard correctness requirement, not just a convention.
