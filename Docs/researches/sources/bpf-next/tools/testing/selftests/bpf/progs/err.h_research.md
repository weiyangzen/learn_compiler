# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/err.h

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/err.h`
Purpose: tiny error-pointer utility header for BPF-side tests. Important symbols are `MAX_ERRNO`, `IS_ERR_VALUE`, asm-based `set_if_not_errno_or_zero()`, `IS_ERR_OR_NULL()`, and `PTR_ERR()`; integration is as helper macros for tests dealing with kernel-style error pointers, with no runtime dependencies beyond inline asm constraints.
