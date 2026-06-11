# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/find_vma_fail1.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/find_vma_fail1.c`
Purpose: negative test proving VMA writes inside `bpf_find_vma()` callback are illegal. Important symbols are callback `write_vma()` mutating `vma->vm_start` and `handle_getpid()` invoking `bpf_find_vma()`; integration is verifier rejection only.
