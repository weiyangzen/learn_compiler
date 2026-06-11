# Research: sources/binutils-gdb/gnulib/import/stat.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/stat.c`
Purpose: replace `stat` to fix trailing-slash bugs on Unix and to fully reimplement Windows path/stat behavior with correct timezone-independent timestamps and better metadata. Important logic on Windows includes slash normalization, root/UNC-root handling, dual strategy (`CreateFile` then `FindFirstFile` fallback), manual errno mapping, and `check_dir` enforcement for stripped trailing slashes; on Unix it calls `stat_time_normalize`. Integration role: primary filesystem metadata portability wrapper; risks/study notes: Windows path semantics are complex here, especially around roots, wildcards, and the fallback path that loses some inode/link fidelity.
