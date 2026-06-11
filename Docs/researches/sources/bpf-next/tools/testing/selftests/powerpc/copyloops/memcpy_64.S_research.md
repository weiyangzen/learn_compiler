# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/memcpy_64.S

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/memcpy_64.S`
Purpose: generic PowerPC `memcpy` assembly, including little-endian fallback and big-endian optimized paths derived from kernel code. Important configuration is `SELFTEST_CASE`, feature sections around VMX-copy substitution, and the aligned/unaligned/tail copy ladders. Integration is with `validate.c` and `memcpy_stubs.S`; risk comes from copied kernel optimization logic plus endianness-specific control flow.
