# Research: sources/bpf-next/tools/testing/selftests/riscv/mm/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/mm/Makefile`
Purpose: builds two small mmap layout tests and a wrapper script that runs them under different stack limits.

Important symbols/configuration: `TEST_GEN_FILES := mmap_default mmap_bottomup`, `TEST_PROGS := run_mmap.sh`, and a combined `$(OUTPUT)/mm` target that links both source files with the shared header.

Dependencies/integration: includes `../../lib.mk`; `CFLAGS` adds local include path and GNU99.

Risks: the `$(OUTPUT)/mm` binary target is unusual because the actual visible runnable tests are `mmap_default` and `mmap_bottomup`; the combined target may just be a build artifact.

Study notes: the real behavior split is enforced by the shell wrapper and `ulimit`, not by one parameterized binary.
