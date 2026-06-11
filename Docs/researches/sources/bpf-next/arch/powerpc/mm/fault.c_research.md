# Research: sources/bpf-next/arch/powerpc/mm/fault.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/fault.c`
- Purpose: central PowerPC page-fault handler covering user/kernel faults, pkeys, KFENCE, bad-fault classification, mmap locking, and signal/OOPS generation.
- Important symbols/config: `___do_page_fault()`, `bad_kernel_fault()`, `access_error()`, `access_pkey_error()`, `mm_fault_error()`, `bad_page_fault()`, `do_bad_segment_interrupt()`. Uses trap/DSISR interpretation macros across BookE/Book3S variants.
- Dependencies/integration: drives `handle_mm_fault()`, exception tables, KUAP/KUEP, perf page-fault events, KFENCE, hugepage special cases, and radix/hash-specific sanity expectations.
- Risks: mixed fast/slow paths with VMA lock under RCU and fallback to full `mmap_lock` make control flow dense. Kernel faults on user addresses are only acceptable in tightly whitelisted exception-table contexts.
- Study notes: split analysis into phases: pre-checks and bad-fault screening, lockless VMA lookup path, full `mmap_lock` retry path, then signal/OOPS exit paths.
