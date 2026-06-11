# Research: sources/bpf-next/arch/arm64/lib/copy_to_user.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/copy_to_user.S`
Kernel-to-user counterpart to `copy_from_user`, exporting `__arch_copy_to_user()`. It reuses `copy_template.S` with normal kernel loads and user-faulting stores, then applies fixup logic to compute the residual byte count after a store fault. Main risk is symmetry assumptions with the template plus the “try one byte harder” path before concluding nothing could be copied.
