# Research: sources/bpf-next/arch/sparc/mm/fault_32.c

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/mm/fault_32.c`
32-bit SPARC page fault handler and register-window spill/fill fault support. `do_sparc_fault()` routes vmalloc faults, user faults, exception-table kernel fixups, OOM/SIGBUS/SIGSEGV delivery, and permission checks; helper paths compute a better `si_addr` from the faulting instruction; `window_overflow_fault`, `window_underflow_fault`, and `window_ret_fault` proactively fault in user stack slots for register windows.

Dependencies include `lock_mm_and_find_vma()`, `handle_mm_fault()`, exception tables, and `safe_compute_effective_address()`. Important risk: in `no_context` the code unconditionally dereferences `entry->fixup` after `search_exception_tables(regs->pc)` with no visible null check, so that path relies on surrounding invariants.
