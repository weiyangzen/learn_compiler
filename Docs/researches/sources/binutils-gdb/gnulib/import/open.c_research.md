# Research: sources/binutils-gdb/gnulib/import/open.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/open.c`
Purpose: replacement `open` that adds POSIX-ish behavior around `O_CLOEXEC`, `O_NONBLOCK` absence, Windows `/dev/null`, trailing-slash bugs, and optional directory-fd emulation for `fchdir`/`fdopendir`. Important symbols/config: `orig_open`, `GNULIB_defined_O_CLOEXEC`, `OPEN_TRAILING_SLASH_BUG`, `REPLACE_FCHDIR`, `REPLACE_OPEN_DIRECTORY`, `_gl_register_fd`, `set_cloexec_flag`; dependencies include `"fcntl.h"`, `"cloexec.h"`, `stat/fstat`, and varargs mode extraction. Integration role: central file-opening portability wrapper; risks/study notes: behavior depends heavily on configure macros, `have_cloexec` probing state, and the dummy-directory-fd path can materially change later `fstat`/`dirfd` semantics.
