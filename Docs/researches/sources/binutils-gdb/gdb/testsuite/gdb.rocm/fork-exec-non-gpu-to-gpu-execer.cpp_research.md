# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-non-gpu-to-gpu-execer.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-non-gpu-to-gpu-execer.cpp`
Non-GPU parent process that `FORK`s, breaks in the parent, and `execl`s the GPU execee in the child. Dependencies are POSIX process APIs and externally defined macros; the integration role is testing debugger transitions from ordinary CPU process to HIP-enabled execee.
