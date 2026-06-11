# Research: sources/bpf-next/arch/x86/mm/fault.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/mm/fault.c`
Purpose: primary x86 page-fault handler, spanning kernel/user faults, errata workarounds, vmalloc sync on 32-bit, signal delivery, and oops/reporting. Important symbols: `handle_page_fault()`, `exc_page_fault`, `do_kern_addr_fault()`, `do_user_addr_fault()`, `page_fault_oops()`, `bad_area_*()`, `access_error()`, `spurious_kernel_fault()`, `vmalloc_fault()` on 32-bit, and multiple errata checks (`is_prefetch`, `is_errata93`, `is_errata100`, `is_f00f_bug`). Dependencies/integration: tightly connected to mm fault core (`handle_mm_fault`), extable fixups, kprobes, KFENCE, KVM async PF, PTI/vsyscall, SMEP/SMAP/PKU/SGX, tracing, and oops infrastructure. Risks: extremely high-complexity control flow where context rules matter (IRQ state, RCU, mmap lock, user vs supervisor semantics); this is a priority study file for understanding x86 MM fault policy and architecture-specific exceptions.
