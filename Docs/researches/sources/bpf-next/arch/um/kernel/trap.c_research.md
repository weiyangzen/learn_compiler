# Research: sources/bpf-next/arch/um/kernel/trap.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/trap.c`
Purpose: page-fault and signal/trap handling for UML kernel and guest userspace. Important symbols: `handle_page_fault()`, `segv_handler()`, `segv()`, `relay_signal()`, `fatal_sigsegv()`, `um_lock_mm_and_find_vma()`. Dependencies: generic VM fault paths, UML fault-info extraction macros, TLB sync for kernel-space faults, architecture fixups, and signal delivery helpers. Integration role: converts host SIGSEGV/SIGBUS/etc. into guest-visible faults or kernel panics and services demand faults against UML mappings. Risks/study notes: UML lacks exception tables, so kernel-fault handling is simplified and more brittle; `current->pagefault_disabled` plus `segv_continue` is a special recovery path, and misuse leads to panics.
