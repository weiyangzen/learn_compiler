# Research: sources/binutils-gdb/gnulib/import/openat.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/openat.c`
Purpose: either wrap native `openat` (`rpl_openat`) to add `O_CLOEXEC` and trailing-slash fixes, or fully emulate `openat` via `/proc/self/fd` then `save_cwd`/`fchdir`/`open`/`restore_cwd`. Important symbols/config: `orig_openat`, `openat_permissive`, `openat_needs_fchdir`, `HAVE_OPENAT`, `OPEN_TRAILING_SLASH_BUG`, and the `saved_cwd` machinery. Integration role: major portability boundary for relative path opening; risks/study notes: emulation changes cwd transiently, has fatal failure paths if cwd restoration fails, and must guard against fd collisions with the saved-cwd descriptor.
