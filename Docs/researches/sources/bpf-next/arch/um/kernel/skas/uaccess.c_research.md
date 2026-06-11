# Research: sources/bpf-next/arch/um/kernel/skas/uaccess.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/skas/uaccess.c`
Purpose: UML implementation of user-memory copy/string/futex primitives by translating guest user VAs to host-backed pages. Important symbols: `virt_to_pte()`, `maybe_map()`, `buffer_op()`, `raw_copy_{from,to}_user()`, `strncpy_from_user()`, `strnlen_user()`, futex atomic ops. Dependencies: page-table walkers, `handle_page_fault()`, `pte_page()`, `page_address()/kmap_atomic()`, `access_ok()`, and guest current `mm`. Integration role: supplies the arch-specific uaccess layer and futex atomics needed by generic kernel code. Risks/study notes: `arch_futex_atomic_op_inuser()` is not truly contention-aware despite the API docs mentioning `-EAGAIN`; correctness depends on host page mapping and preemption/pagefault disable windows, especially on 64-bit direct `page_address()` paths.
