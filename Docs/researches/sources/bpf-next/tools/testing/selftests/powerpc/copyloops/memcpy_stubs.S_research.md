# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/memcpy_stubs.S

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/memcpy_stubs.S`
Purpose: rename the tested routines to the validation harness’ expected symbol names. It maps `memcpy` to `test_memcpy` and `backwards_memcpy` to `test_backwards_memcpy` using unconditional branches. Integration is binary glue only.
