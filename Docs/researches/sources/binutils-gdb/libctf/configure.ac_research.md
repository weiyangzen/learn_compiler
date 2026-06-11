# Research: sources/binutils-gdb/libctf/configure.ac

Source group: `group-000513-ca6435c6962d`
Grouped report: `Docs/researches/groups/group-000513-ca6435c6962d_research.md`

## `sources/binutils-gdb/libctf/configure.ac`
Purpose: Autoconf entrypoint for `libctf`; probes compiler/toolchain/platform behavior and emits `Makefile` plus `config.h`.

- Important configuration:
  - Initializes `libctf` `1.2.0`, defaults to static builds via `AC_DISABLE_SHARED`, then enables libtool with `LT_INIT`.
  - Enables warning sets through `ACX_PROG_CC_WARNING_*`; `-Werror` is opt-in via `--enable-werror-always`.
  - Detects `mmap`, `dlsym`, zlib, `pread`, `qsort_r` signature, `O_CLOEXEC`, endian helpers, `byteswap.h`, `valgrind/valgrind.h`.
  - Adds `ENABLE_LIBCTF_HASH_DEBUGGING` and `AM_CONDITIONAL` for expensive dedup-hash tracing.
  - Probes whether linked `bfd` has ELF support and defines `HAVE_BFD_ELF`.
  - Handles linker symbol-versioning support, falling back from version scripts to `-export-symbols-regex`.
- Dependencies:
  - Tightly coupled to binutils tree pieces: `bfd`, `libiberty`, `LIBINTL`, zlib, texinfo, Tcl/Expect, libtool, automake macros.
  - Generates feature macros consumed by files like `ctf-decls.h` and `ctf-endian.h`.
- Integration role:
  - Decides ABI-affecting portability shims (`qsort_r`, `O_CLOEXEC`, version scripts, endianness macros).
  - Controls whether docs/tests/debugging helpers are built.
- Risks:
  - Several platform hacks are fragile: Solaris disables `mmap`; Windows/Cygwin DLL logic rewrites link flags manually.
  - `qsort_r` and linker-version-script probes are correctness-critical; a false positive would break runtime behavior or shared-library exports.
  - BFD ELF probe rewrites `CC/CFLAGS/LDFLAGS/LIBS` temporarily; subtle tree-layout assumptions exist.
- Study notes:
  - Read alongside generated `config.h` and exported-symbol files `libctf.ver`/`libctf-nobfd.ver`.
  - The `qsort_r` detection directly explains the wrapper logic in `ctf-decls.h`.
