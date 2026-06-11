# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/rocm-test-utils.h

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/rocm-test-utils.h`
Shared ROCm test utility header defining `CHECK(cmd)` for HIP error checking and `WAIT_MEM` for architecture-dependent memory completion barriers. It is ABI/tooling relevant because many tests depend on these macros for deterministic synchronization and readable failure reporting.
