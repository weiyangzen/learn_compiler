# Research: sources/binutils-gdb/libiberty/rename.c

Source group: `group-000525-f0e5b7cb4630`
Grouped report: `Docs/researches/groups/group-000525-f0e5b7cb4630_research.md`

## `sources/binutils-gdb/libiberty/rename.c`
Purpose: fallback `rename()` implementation for platforms lacking a native or suitable one.

Important symbols/configuration: guarded by `HAVE_CONFIG_H` and `HAVE_UNISTD_H`; implementation is a simple `link`/`unlink` sequence. Logic is: try `link(zfrom, zto)`, if destination exists (`errno == EEXIST`) unlink it and retry linking, then unlink the source.

Dependencies: `ansidecl.h`, optional `config.h`, `errno.h`, and `unistd.h` for `link`/`unlink`.

Integration role: portability shim inside libiberty, supplying libc-like behavior to higher-level code without requiring platform support.

Risks: semantics do not fully match a true atomic `rename(2)`. Cross-filesystem renames will fail, there is a race window around removing/recreating `zto`, metadata/ACL behavior follows hard-link semantics, and directories/special files may not behave like native `rename`. Error reporting is limited to raw syscall failures.

Study notes: this is intentionally minimal. When reviewing callers, treat it as “best-effort same-filesystem file replacement,” not as a drop-in equivalent for all POSIX `rename` guarantees.
