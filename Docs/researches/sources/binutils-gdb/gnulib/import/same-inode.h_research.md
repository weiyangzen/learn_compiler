# Research: sources/binutils-gdb/gnulib/import/same-inode.h

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/same-inode.h`
Purpose: macro abstraction for deciding whether two `stat` results definitely identify the same file. Important platform splits are VMS multiword inode comparison, Windows optional `_GL_WINDOWS_STAT_INODES`, and the generic `(st_ino, st_dev)` comparison. Integration role: used by rename/link logic to work around platform bugs; study note: on some Windows configurations the macro is deliberately always false because `stat` lacks usable inode data.
