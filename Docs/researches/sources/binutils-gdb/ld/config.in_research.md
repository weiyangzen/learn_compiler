# Research: sources/binutils-gdb/ld/config.in

Source group: `group-000493-b7132ebc55b4`
Grouped report: `Docs/researches/groups/group-000493-b7132ebc55b4_research.md`

## `sources/binutils-gdb/ld/config.in`
- Purpose: Autoheader-generated template for `config.h`. It declares the compile-time feature macros and policy defaults that `configure` may define for the linker.
- Important symbols/configuration:
  - Linker policy defaults: `DEFAULT_*` macros cover ELF hash style, compressed debug sections, executable stack policy, RWX segment policy, TLS tag defaults, `DT_RUNPATH` vs `DT_RPATH`, `-z` defaults like `RELRO`, `SEPARATE_CODE`, `MEMORY_SEAL`, and `MARK_PLT`.
  - Feature toggles: `ENABLE_CHECKING`, `ENABLE_LIBCTF`, `ENABLE_NLS`, `SUPPORT_ERROR_HANDLING_SCRIPT`, `WITH_XXHASH`, `HAVE_JANSSON`, `HAVE_ZSTD`.
  - Platform capability probes: `HAVE_*` macros for headers, functions, declarations, and OS-specific facilities (`HAVE_ELF_HINTS_H`, `HAVE_WINDOWS_H`, `HAVE_MMAP`, `HAVE_MALLINFO2`, etc.).
  - Package/build identity: `PACKAGE*`, `VERSION`, `LT_OBJDIR`.
  - Portability/environment defines: `_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_FILE_OFFSET_BITS`, `_LARGE_FILES`, `_DARWIN_USE_64_BIT_INODE`.
  - Include-order enforcement: glibc-specific check errors if `config.h` is not included before system headers.
- Dependencies:
  - Generated from `configure.ac` by `autoheader`; actual values are supplied later by `configure` into `config.h`.
  - Consumed by C sources in `ld` to conditionally compile platform support and default behaviors.
- Integration role: This file defines the contract between configure-time detection and compile-time linker behavior. The visible makefile’s `CONFIG_HEADER = config.h` and `stamp-h1` logic turn this template into the concrete header that governs ABI-relevant defaults and optional subsystem inclusion.
- Risks:
  - Default-policy macros here can change linker behavior without source edits; research on runtime behavior must account for configured values, not just code paths.
  - Many macros are platform- or distro-sensitive, so behavior differences across builds can be large even with identical sources.
  - The include-order assertion can break noncompliant source files in glibc environments, which is intentional but easy to trip during refactors.
- Study notes:
  - Treat `config.in` as a menu of possible build-time states, not evidence of enabled features.
  - The most relevant macros for linker semantics are the `DEFAULT_*` policy defines and optional library toggles like `ENABLE_LIBCTF`, `HAVE_JANSSON`, and `HAVE_ZSTD`.
