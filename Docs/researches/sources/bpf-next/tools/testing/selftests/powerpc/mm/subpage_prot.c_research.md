# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/subpage_prot.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/subpage_prot.c`
Exercises the `subpage_prot` syscall on 64K pages by marking selected 4K subpages read-only or inaccessible, then performing inline-asm loads/stores and checking faults via `dar` and a `SIGSEGV` handler that advances `nip`. It depends on PowerPC-only syscall support, exact subpage bit encoding in the `map[]`, and a generated temp file for file-backed tests; the main risk is intimate coupling to low-level fault reporting and page-size assumptions.
