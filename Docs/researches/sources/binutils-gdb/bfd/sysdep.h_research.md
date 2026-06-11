# Research: sources/binutils-gdb/bfd/sysdep.h

Source group: `group-000150-3cbcc062b091`
Grouped report: `Docs/researches/groups/group-000150-3cbcc062b091_research.md`

## `sources/binutils-gdb/bfd/sysdep.h`
- Purpose: BFD-wide host abstraction header that must be included instead of `config.h`; it centralizes libc/system headers, missing declarations, portability constants, and localization glue.
- Important configuration: includes `config.h`, `fopen-bin.h` or `fopen-same.h`, `filenames.h`; defines fallback `O_*`, `SEEK_*`, `MAP_*`, `offsetof`, `getuid`, `getgid`; declares missing libc APIs (`ffs`, `stpcpy`, `strtoull`, `ftello*`, `fseeko*`) when configure says declarations are absent.
- Dependencies: almost every BFD source includes this first. It expects configure-generated feature macros such as `HAVE_SYS_TYPES_H`, `ENABLE_NLS`, `USE_BINARY_FOPEN`, `HAVE_DECL_*`.
- Integration role: provides a stable portability baseline so backend files can use common APIs without repeating feature checks. The NLS block also forces BFD to use its own gettext domain rather than inheriting a caller’s domain.
- Risks: changing fallback macros here has library-wide impact; the `_LIBINTL_H` / `_LIBGETTEXT_H` suppression trick is subtle but necessary for `--disable-nls`; any mismatch between configure probes and actual system headers can break prototypes or cause ABI-signature drift.
- Study notes: this file is infrastructure, not algorithmic logic. The most relevant behavior to remember is “include `sysdep.h`, not `config.h`” and that `_()` is defined here for all BFD code.
