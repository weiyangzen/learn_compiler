# Research: sources/binutils-gdb/gnulib/import/eloop-threshold.h

Source group: `group-000419-f80d3b759cd8`
Grouped report: `Docs/researches/groups/group-000419-f80d3b759cd8_research.md`

## `sources/binutils-gdb/gnulib/import/eloop-threshold.h`
Purpose: computes a conservative symlink traversal threshold for diagnosing `ELOOP`. Important logic is `__eloop_threshold()`, using `SYMLOOP_MAX` or `_SC_SYMLOOP_MAX` but never below `MIN_ELOOP_THRESHOLD` (default 40). Integration role is shared loop-protection policy for pathname resolution code such as `canonicalize-lgpl.c`. Risk/study note: this deliberately chooses a larger safety margin than the minimum POSIX guarantee.
