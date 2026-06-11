# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/large_vm_gpr_corruption.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/large_vm_gpr_corruption.c`
Targets a specific hash-MMU large-address bug that could corrupt `r9-r13` during SLB faults while saving PPR: it creates 64 sparse 1PB-region mappings, touches them in inline asm while snapshotting/restoring GPRs, and repeatedly forks until a timeout. Dependencies are hash MMU, 64K pages, and precise inline-asm constraints; study note is that this is a directed regression for a documented kernel bug, not a general VM test.
