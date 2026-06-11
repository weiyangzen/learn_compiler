# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-core.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-core.c`
Purpose: enables Guarded Control Stack, captures `GCSPR_EL0`, then deliberately violates return integrity to test signal/core reporting. Important symbols: `HWCAP_GCS`, shadow-stack `prctl` constants, syscall macro `my_syscall2`, register-read macro `get_gcspr`, `function(unsigned long *gcspr)`, and `main`; dependencies are Linux AArch64 auxv, `prctl`, raw `svc`, and system-register access. Integration/risk/study: this is tightly bound to Linux GCS ABI and tests debugger interpretation of GCS failures; main risks are kernel/hardware availability and the nonstandard “must not return after enabling GCS” control flow.
