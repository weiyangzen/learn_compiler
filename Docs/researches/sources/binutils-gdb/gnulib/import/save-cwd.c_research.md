# Research: sources/binutils-gdb/gnulib/import/save-cwd.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/save-cwd.c`
Purpose: save/restore cwd via either an open directory fd (`open(".", O_SEARCH|O_CLOEXEC)`) or a fallback `getcwd` string. Important symbols are `save_cwd`, `restore_cwd`, `free_cwd`, optional `fd_safer_flag`, and fallback `chdir_long`; dependencies include `"save-cwd.h"`, `"unistd--.h"`, `"chdir-long.h"`, and optionally `"fcntl--.h"`. Integration role: core building block for `openat`/relative-at emulation; risks/study notes: behavior depends on `fchdir` availability and on the caller reliably calling `free_cwd`.
