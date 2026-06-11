# Research: sources/bpf-next/arch/microblaze/mm/fault.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/microblaze/mm/fault.c`
Contains MicroBlaze page-fault handling: `store_updates_sp()`, `bad_page_fault()`, and `do_page_fault()`. It bridges architecture fault state (`regs`, ESR/EAR) into generic Linux VMA and `handle_mm_fault()` logic.

Key behavior includes kernel/user distinction, exception-table fixups for kernel faults, stack-growth validation for `VM_GROWSDOWN`, retry handling with `mmap_read_trylock()`, and signal/OOPS routing via `_exception()`, `die()`, and `force_sig_fault()`. Dependencies include perf fault accounting, uaccess for instruction fetch in `store_updates_sp()`, and generic MM fault helpers. Risks: stack-growth rules are architecture-specific and easy to regress, the ESR bit interpretation is subtle, and lock/retry paths depend on exact `VM_FAULT_*` semantics.
