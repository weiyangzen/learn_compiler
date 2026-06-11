# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-gpu-to-non-gpu-execer.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-gpu-to-non-gpu-execer.cpp`
GPU-using parent that first launches `kernel1` to initialize the runtime, then `fork`s and `exec`s a non-GPU execee in the child, and finally launches `kernel2` which calls `break_here_execer`. Dependencies are HIP runtime, `rocm-test-utils.h`, and test-provided macros `FORK`/`EXECEE`; the study point is runtime state across fork/exec boundaries.
