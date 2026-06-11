# Research: sources/babeltrace/tests/utils/common.c

Source group: `group-000046-fca102391379`
Grouped report: `Docs/researches/groups/group-000046-fca102391379_research.md`

## `sources/babeltrace/tests/utils/common.c`
Defines `recursive_rmdir()` for test cleanup using `nftw()` with depth-first physical traversal. Key helper `nftw_recursive_rmdir` deletes regular files with `unlink()` and directories on postorder `FTW_DP`; dependencies are POSIX filesystem APIs. Risks: return values from `unlink`, `rmdir`, and `nftw` are ignored, so test helpers may silently fail.
