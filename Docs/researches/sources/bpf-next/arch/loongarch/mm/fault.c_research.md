# Research: sources/bpf-next/arch/loongarch/mm/fault.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/fault.c`
- Purpose: page-fault handler for kernel and user faults, including RCU fast path, mmap-locked slow path, signal generation, and kernel fault fixups.
- Important symbols: `spurious_fault()`, `no_context()`, `do_sigsegv()`, `do_sigbus()`, `__do_page_fault()`, and `do_page_fault()`.
- Dependencies/integration: uses generic `handle_mm_fault`, exception fixup infrastructure, KFENCE, perf accounting, kprobes, and LoongArch-specific `exception_era(regs)` semantics.
- Risks: execution-permission checks are tied to whether the fault address equals the exception PC; kernel faults fall through to fixup/KFENCE/oops path; RCU vs mmap-lock retry sequencing must match generic MM expectations.
- Study notes: good file for understanding LoongArch split between user-range detection (`__UA_LIMIT`) and kernel/vmalloc handling.
