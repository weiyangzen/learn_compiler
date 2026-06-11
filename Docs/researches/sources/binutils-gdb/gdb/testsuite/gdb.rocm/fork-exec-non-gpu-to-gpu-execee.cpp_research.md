# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-non-gpu-to-gpu-execee.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-non-gpu-to-gpu-execee.cpp`
GPU execee for the inverse fork/exec scenario: launches `kernel` calling `break_here_execee` and synchronizes with `CHECK`. It is intentionally minimal because the interesting behavior is process transition, not kernel logic.
