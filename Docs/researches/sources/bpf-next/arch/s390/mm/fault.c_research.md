# Research: sources/bpf-next/arch/s390/mm/fault.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/fault.c`
- Purpose: main s390 page-fault/protection-fault handling for user and kernel faults, including DAT faults, NX faults, KFENCE, secure-storage access, and user signal delivery.
- Important symbols: `is_kernel_fault()`, `get_fault_address()`, `fault_is_write()`, `do_exception()`, `handle_fault_error_nolock()`, `do_protection_exception()`, `do_dat_exception()`, and `do_secure_storage_access()` under `CONFIG_KVM`.
- Dependencies/config: uses TEID decoding from `regs->int_parm_long`, generic MM fault helpers (`lock_vma_under_rcu`, `handle_mm_fault`), `fixup_exception()`, `kfence_handle_page_fault()`, and UV/secure-memory helpers.
- Integration role: architecture entry point from low-level trap code into Linux MM; also feeds diagnostics (`dump_fault_info()`) and sysctl `kernel/userprocess_debug`.
- Risks: multiple special cases mutate `psw.addr`, especially suppressing protection exceptions and NX-induced TEID rewriting. Locking transitions between VMA lock, mmap lock, and no-lock fatal paths are subtle.
- Study notes: protection exceptions may carry invalid TEID payload unless bit 61 is set. Secure-storage handling has separate kernel/user paths and uses folio operations for user mappings.
