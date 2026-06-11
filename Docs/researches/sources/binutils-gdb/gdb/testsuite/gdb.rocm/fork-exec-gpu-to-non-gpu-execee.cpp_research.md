# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-gpu-to-non-gpu-execee.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-gpu-to-non-gpu-execee.cpp`
Non-GPU execee containing only `break_here_execee()` and `main`. It exists as the target of an `execl` from a GPU-using parent process, so the code is intentionally bare.
