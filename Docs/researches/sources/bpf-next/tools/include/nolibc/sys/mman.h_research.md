# Research: sources/bpf-next/tools/include/nolibc/sys/mman.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/mman.h`
Purpose: mmap-family wrappers.

Important symbols/configuration: `_sys_mmap` with `mmap2` page-shift fallback, public `mmap`, `_sys_mremap`/`mremap`, `_sys_munmap`/`munmap`.

Dependencies/integration: depends on `arch.h` and `sys.h`; may be overridden by arch-specific `_sys_mmap` as in s390.

Risks/study notes: pointer-return error handling is manual via `>= -4095UL` check. `mremap` wrapper always passes a fifth argument.
