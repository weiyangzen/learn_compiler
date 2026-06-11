# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/large_vm_fork_separation.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/large_vm_fork_separation.c`
Validates copy-on-write separation for mappings above 512TB on 64K-page kernels: parent maps at `512ul << 40`, writes `1`, forks, child writes its PID, and pipes synchronize a parent re-read to ensure the child’s write is not visible. Dependencies are `MAP_FIXED_NOREPLACE`, 64K pages, and large-address-space kernel support; main risk is environment sensitivity if the kernel lacks 4TB/extended-id support.
