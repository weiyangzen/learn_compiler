# Research: sources/binutils-gdb/gnulib/import/glob.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/glob.c`
Purpose: main glob implementation, including brace expansion, tilde expansion, directory traversal, fnmatch-based filtering, and result collation/sorting. It supports both libc-internal and gnulib-standalone builds.

Important symbols: `__glob`, `glob_in_dir`, `prefix_array`, `glob_lstat`, `next_brace_sub`, `glob_use_alloca`, `GLOB_ALTDIRFUNC`, `GLOB_TILDE`, `GLOB_BRACE`. It uses `glob_internal.h` to classify patterns and `scratch_buffer`/flexible-array blocks to collect results.

Dependencies: `glob.h`, `fnmatch.h`, `flexmember.h`, `glob_internal.h`, `scratch_buffer.h`, directory/stat APIs, passwd APIs for tilde expansion. Integration role is the higher-level pathname expansion engine built on top of `fnmatch`.

Risks/study notes: this is a large portability-heavy implementation with many OS-specific path rules, especially Windows drive handling and tilde behavior. Memory-management paths are intricate; many failure branches collapse partial results into `GLOB_NOSPACE` after freeing accumulated names.
