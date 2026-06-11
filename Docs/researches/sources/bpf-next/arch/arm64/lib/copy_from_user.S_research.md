# Research: sources/bpf-next/arch/arm64/lib/copy_from_user.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/copy_from_user.S`
Fault-tolerant user-to-kernel copy backend `__arch_copy_from_user()`. It defines load/store macro variants for the shared `copy_template.S`, uses user-faulting load primitives and final single-byte retry logic, and returns uncopied bytes. Dependencies are `asm-uaccess.h`, cache/alignment assumptions, and the template contract; study it jointly with `copy_to_user.S` and `copy_template.S` because behavior is largely template-driven.
