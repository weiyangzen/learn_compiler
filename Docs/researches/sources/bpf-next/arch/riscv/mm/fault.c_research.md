# Research: sources/bpf-next/arch/riscv/mm/fault.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/fault.c`
- Purpose and integration: main page-fault handler, covering kernel/user faults, vmalloc synchronization faults, VMA locking, retries, signals, and fatal kernel fault reporting.
- Key symbols/config/deps/risks: `handle_page_fault()` coordinates `lock_vma_under_rcu()`/`lock_mm_and_find_vma()`, `handle_mm_fault()`, `fixup_exception()`, and `do_trap()`. Study the special kernel-uaccess-without-`SR_SUM` check and the vmalloc fault path: both are architecture-specific and easy to miss in higher-level MM reading.
