# Research: sources/bpf-next/arch/s390/include/asm/types.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/types.h`
Kernel-private extension over `uapi/asm/types.h` adding `union register_pair` as a 128-bit even/odd register view. This is a low-level helper used by inline asm wrappers such as SIGP.
