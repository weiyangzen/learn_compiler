# Research: sources/bpf-next/arch/arm64/mm/fault.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/mm/fault.c`
Primary arm64 synchronous memory fault handler. It decodes ESR/FAR into `fault_info`, distinguishes EL0/EL1 faults, drives `handle_mm_fault()`, handles PAN/pKVM/MTE/GCS/PKU/KFENCE/APEI cases, sanitizes ESR for user delivery, and contains kernel-fault reporting helpers like `show_pte()` and `die_kernel_fault()`. This file integrates architecture exceptions with generic MM fault resolution; biggest risks are the many feature-specific special cases and the split between recoverable fixups, spurious translation faults, and fatal kernel aborts.
