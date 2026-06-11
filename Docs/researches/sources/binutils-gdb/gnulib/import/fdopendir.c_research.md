# Research: sources/binutils-gdb/gnulib/import/fdopendir.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/fdopendir.c`
Purpose: portability layer for `fdopendir`, plus `rpl_fdopendir` validation when a native implementation exists but is buggy. It either uses `/proc/self/fd/...`, platform-specific directory-name metadata, or a `save_cwd`/`fchdir`/`opendir(".")` fallback.

Important symbols: `fdopendir`, `rpl_fdopendir`, `fdopendir_with_dup`, `fd_clone_opendir`, `REPLACE_FCHDIR`, `EXPECTED_ERRNO`. The duplicate/close dance tries to preserve the original numeric fd for implementations where `DIR*` is fd-backed.

Dependencies: `openat.h`, `openat-priv.h`, `save-cwd.h`, optional `dirent--.h`, and native `dirfd`, `dup`, `fchdir`, `opendir`. Integration role is deep in gnulib’s fd-relative directory handling and interacts with openat/fchdir replacements.

Risks/study notes: very sensitive to fd ownership rules and races with other fd-allocating code/threads; comments explicitly warn callers not to close/modify `fd` after success. Failure paths may call `openat_save_fail` / `openat_restore_fail`, so some “recovery” errors are fatal, not ordinary `errno` returns.
